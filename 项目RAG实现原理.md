# 项目 RAG 实现原理

> 本文档深入讲解 AI 模拟面试系统中两套 RAG 的完整技术链路，适合面试前快速复习和深入理解。

---

## 一、概述

项目实现了两套 RAG，核心差异如下：

| 对比维度 | 题库 RAG | 知识库 RAG |
|---------|---------|------------|
| 数据来源 | 结构化题库（题目 + 参考答案 + 采分点） | 非结构化文档（PDF / TXT / MD） |
| 向量单元 | 整道题（题面 + 参考答案） | 文档 Chunk（500 字） |
| 主要用途 | 面试出题 + 评分依据 | 辅助 AI 回答知识性问题 |
| 接入主业务 | ✅ 是（核心链路） | 作为扩展功能 |
| 存储表 | `question_bank` | `knowledge_chunks` |

---

## 二、题库 RAG

### 2.1 数据模型

```
QuestionBank
├── id
├── question          # 题面
├── reference_answer  # 参考答案
├── key_points        # 采分点（JSON 数组）
├── category          # 题目分类（technical / project / system-design 等）
├── position_tag      # 岗位标签（python_backend / java_backend 等）
├── difficulty        # 难度（easy / medium / hard）
├── embedding         # pgvector 向量（1536 维）
├── embedding_text    # 向量化时使用的原始文本（题面 + 参考答案）
├── use_count         # 使用次数
└── is_active         # 是否启用
```

### 2.2 向量化（Indexing）阶段

```
题目入库 / 更新
     │
     ▼
_build_embedding_text(question, reference_answer)
  → "题面内容\n\n参考答案：参考答案内容"
     │
     ▼
DashScope Embedding API（通义千问 text-embedding）
  → 1536 维 float 向量
     │
     ▼
存入 PostgreSQL pgvector 字段（question_bank.embedding）
```

**关键代码（`question_bank_service.py`）：**
```python
def _build_embedding_text(question: str, reference_answer: str | None) -> str:
    parts = [question.strip()]
    if reference_answer and reference_answer.strip():
        parts.append(f"参考答案：{reference_answer.strip()}")
    return "\n\n".join(parts)
```

**为什么把参考答案一起向量化？**
- 题面语义 + 答案语义共同决定检索方向
- 当检索 query 包含答案关键词时，召回精度更高
- 例如 query "Python GIL 多线程"，含有「GIL 详细解释」答案的题目会被更准确地召回

### 2.3 支持批量异步向量化

管理后台批量导入题目后，触发 Celery 异步任务批量向量化，避免阻塞 API：

```
POST /admin/question-bank/batch-embed
    │
    ▼
Celery Task: batch_embed_questions(question_ids)
    │
    ▼
QuestionBankService.batch_embed_sync(question_ids)
    │
    ▼
embed_texts([text1, text2, ...])  # DashScope 批量 Embedding
    │
    ▼
回写数据库 embedding 字段
```

### 2.4 检索（Retrieval）阶段

**检索 Query 构造：**
```python
def _build_retrieval_query(target_position, parsed_resume):
    skills = parsed_resume.get("skills") or []
    top_skills = " ".join(str(s) for s in skills[:8])
    return f"{target_position} {top_skills}".strip()
    # 例：「Python 后端工程师 FastAPI SQLAlchemy Redis Docker」
```

**pgvector 语义检索（`question_bank_service.py`）：**
```python
stmt = (
    select(
        QuestionBank.id,
        QuestionBank.question,
        QuestionBank.reference_answer,
        QuestionBank.key_points,
        QuestionBank.embedding.cosine_distance(query_vec).label("distance"),
    )
    .where(
        QuestionBank.is_active == True,
        QuestionBank.embedding.is_not(None),
        QuestionBank.embedding.cosine_distance(query_vec) <= distance_threshold,
    )
    .order_by(QuestionBank.embedding.cosine_distance(query_vec))
    .limit(k)
)
```

- `cosine_distance = 1 - cosine_similarity`
- `distance_threshold = 1 - min_score`（默认 min_score=0.7，即 distance ≤ 0.3）
- 返回按相似度从高到低排序的题目列表

### 2.5 三级出题策略

```
构造 query → DashScope Embedding → pgvector 召回
         │
         ├── 召回数 >= total_questions（充分）
         │       └── AIService.select_and_adapt_questions()
         │           → AI 从候选题中选题，微调题面贴合候选人背景
         │
         ├── 0 < 召回数 < total_questions（不足）
         │       └── 第一次召回不足 → 放宽 position_tag 限制再召一次
         │           → AIService.generate_with_seeds()
         │           → AI 以召回题为「种子」补全剩余题目
         │
         └── 召回数 = 0（为空）
                 └── AIService.generate_questions()
                     → 纯 AI 根据简历 + 岗位生成全套题目（兜底）
```

**放宽 position_tag 的二次召回：**
```python
if len(candidates) < total_questions:
    relaxed = await QuestionBankService.retrieve_questions(
        query=query,
        db=db,
        k=recall_k,
        position_tag=None,   # 不限制岗位标签
        difficulty=difficulty,
        min_score=settings.QUESTION_BANK_MIN_SCORE,
    )
    # 去重合并
    seen = {c["id"] for c in candidates}
    for c in relaxed:
        if c["id"] not in seen:
            candidates.append(c)
```

### 2.6 AI 选题与微调（充分分支）

```python
# AIService.select_and_adapt_questions()
# Prompt 核心逻辑：
# - 传入所有候选题（含相似度分数）
# - 传入简历背景 + 目标岗位 + 难度
# - 要求 AI：
#   1. 从候选题中选出最相关的 N 题
#   2. 微调题面措辞贴合候选人具体背景
#   3. 保留 reference_answer 和 key_points（评分依据不变）
```

---

## 三、知识库 RAG

### 3.1 数据模型

```
KnowledgeDocument          KnowledgeChunk
├── id                     ├── id
├── title                  ├── document_id（外键）
├── category               ├── chunk_index（顺序编号）
├── file_type              ├── content（chunk 文本）
├── status                 └── embedding（pgvector）
├── chunk_count
└── is_active
```

### 3.2 文档处理流水线（Indexing）

```
管理员上传文档（PDF / TXT / MD）
     │
     ▼
_extract_text(file_bytes, file_type)
  ├── PDF → pdfplumber 逐页提取文本
  └── TXT/MD → 按编码（utf-8 / gbk）解码
     │
     ▼
RecursiveCharacterTextSplitter
  ├── chunk_size = 500
  ├── chunk_overlap = 50
  └── separators = ["\n\n", "\n", "。", "！", "？", ".", " "]
     │
     ▼
embed_texts(chunks)  # DashScope 批量 Embedding
     │
     ▼
批量写入 knowledge_chunks 表（每条含 embedding）
     │
     ▼
更新 KnowledgeDocument.status = "indexed"
```

**RecursiveCharacterTextSplitter 参数选择：**
- `chunk_size=500`：中文 500 字约等于一段完整论述，语义完整
- `chunk_overlap=50`：重叠保证 chunk 边界处的上下文不丢失
- `separators` 中文优先：优先在自然段 `\n\n` 处切分，其次句号、感叹号等

### 3.3 知识库语义检索

```python
# KnowledgeService.retrieve_chunks()
stmt = (
    select(
        KnowledgeChunk.id,
        KnowledgeChunk.document_id,
        KnowledgeChunk.content,
        KnowledgeChunk.embedding.cosine_distance(query_vec).label("distance"),
    )
    .join(KnowledgeDocument, ...)
    .where(
        KnowledgeChunk.embedding.is_not(None),
        KnowledgeDocument.is_active == True,
        KnowledgeChunk.embedding.cosine_distance(query_vec) <= distance_threshold,
    )
    .order_by(KnowledgeChunk.embedding.cosine_distance(query_vec))
    .limit(k)
)
```

- `min_score = 0.3`（比题库 RAG 宽松），适合文档知识检索
- 默认 `k=4`，取最相关的 4 个 chunk 注入 Prompt

---

## 四、Embedding 服务封装

**统一 Embedding 入口（`app/services/common/embedding.py`）：**

```
embed_text(text: str) → list[float]
    → DashScope text-embedding API（单条）

embed_texts(texts: list[str]) → list[list[float]]
    → DashScope text-embedding API（批量）

embed_texts_sync(texts: list[str]) → list[list[float]]
    → 供 Celery（无事件循环环境）使用的同步版本
```

**为什么选 DashScope Embedding？**
- 通义千问 Embedding 模型对中文语义理解效果好
- API 接入简单（与 OpenAI Embedding 接口类似）
- 向量维度 1536，与 pgvector 兼容

---

## 五、pgvector 技术细节

### 5.1 为什么选 pgvector？

- 项目已有 PostgreSQL，无需引入额外向量数据库（Pinecone / Milvus / Weaviate）
- `pgvector` 扩展直接在 PostgreSQL 中添加向量类型和索引，降低运维复杂度
- 可以在同一 SQL 查询中结合结构化过滤（`position_tag`, `difficulty`）和向量检索

### 5.2 向量字段声明（SQLAlchemy 模型）

```python
from pgvector.sqlalchemy import Vector

class QuestionBank(Base):
    embedding = Column(Vector(1536), nullable=True)
```

### 5.3 索引类型

pgvector 支持两种索引：
- **HNSW**（推荐）：召回精度高，适合大规模向量库
- **IVFFlat**：构建速度快，但召回精度略低

> 项目当前规模（题库百~千题量级），不加索引的暴力扫描（exact search）足够，生产环境扩大后可加 HNSW 索引。

### 5.4 cosine_distance vs 其他距离

| 距离类型 | pgvector 操作符 | 特点 |
|---------|---------------|------|
| 余弦距离 | `<=>` | 对向量长度不敏感，适合文本语义 |
| L2 欧氏距离 | `<->` | 对向量幅度敏感 |
| 内积 | `<#>` | 需要归一化向量 |

项目使用 `cosine_distance`（余弦距离），最适合文本 Embedding 场景。

---

## 六、RAG 关键参数汇总

| 参数 | 题库 RAG | 知识库 RAG | 说明 |
|------|---------|------------|------|
| `min_score` | 0.7 | 0.3 | 相似度阈值，题库要求更精准 |
| `k`（召回数） | `total * RECALL_FACTOR`（约 2-3x） | 4 | 多召回后再 AI 选题 |
| 向量维度 | 1536 | 1536 | DashScope 默认维度 |
| chunk 策略 | 整题（不切分） | 500 字 / 50 字 overlap | 题目本身已是最小单元 |

---

## 七、RAG 常见面试问题

### Q：RAG 和 Fine-tuning 有什么区别，项目为什么选 RAG？

> - Fine-tuning 把知识注入模型权重，更新成本高，且知识更新需要重新训练
> - RAG 把知识存在外部库，检索时动态注入 Prompt，更新只需重建索引
> - 本项目题库会频繁更新（管理员随时增删题目），RAG 更合适
> - RAG 还能在 Prompt 中注入 reference_answer 和 key_points，提供可解释的评分依据

---

### Q：向量召回的精度如何保证？

> 1. **向量化策略**：题面 + 参考答案共同向量化，语义信息更丰富
> 2. **相似度阈值**：`min_score=0.7` 过滤低相关题目
> 3. **结构化过滤**：SQL WHERE 子句叠加 `position_tag` 和 `difficulty` 约束
> 4. **超召回**：`recall_k = total * RECALL_FACTOR`，多召回候选题后由 AI 精选

---

### Q：召回失败怎么兜底？

> 三级兜底：
> 1. 题库充分 → AI 选题 + 微调
> 2. 题库不足 → 放宽 position_tag 限制二次召回，AI 种子补全
> 3. 题库为空 → 纯 AI 生成（退化到传统方案）

---

### Q：chunk 怎么选大小？

> - chunk 太小：语义不完整，检索召回片段缺少上下文
> - chunk 太大：一个 chunk 包含多个主题，检索准确性下降
> - 500 字是中文场景的经验值，约等于一个完整的技术论述段落
> - `overlap=50` 避免边界处关键信息被截断
