# 03 - RAG 技术深度解析

> 本文档详解项目中两套 RAG 系统的实现原理、代码链路和面试要点。

---

## 一、RAG 系统全景

本项目实现了 **两套 RAG**：

| RAG 类型 | 定位 | 数据源 | 用途 |
|----------|------|--------|------|
| **题库 RAG** | 核心业务 | 结构化题目（题面+答案+采分点） | 面试出题 + 评分标准 |
| **知识库 RAG** | 辅助补充 | 非结构化文档（PDF/TXT/MD/DOCX） | 知识增强 |

```mermaid
flowchart LR
    subgraph 题库RAG[题库 RAG - 核心]
        QA1[题目录入] --> QA2[embedding_text拼接<br/>题面+答案]
        QA2 --> QA3[DashScope 向量化<br/>1024维]
        QA3 --> QA4[pgvector 存储<br/>HNSW索引]
        QA4 --> QA5[面试时语义召回]
        QA5 --> QA6[AI选题+评分]
    end
    
    subgraph 知识RAG[知识库 RAG - 辅助]
        KB1[文档上传] --> KB2[文本提取]
        KB2 --> KB3[RecursiveCharacterTextSplitter<br/>500字+50overlap]
        KB3 --> KB4[批量向量化<br/>每批25条]
        KB4 --> KB5[pgvector 存储]
        KB5 --> KB6[语义检索 Top-K=4]
    end
```

---

## 二、题库 RAG 详解（核心）

### 2.1 数据模型

```python
# app/models/question_bank.py
class QuestionBank(Base):
    __tablename__ = "question_bank"
    
    id = Column(Integer, primary_key=True)
    category = Column(String(50))         # python/java/vue/系统设计
    position_tag = Column(String(50))     # 岗位标签
    difficulty = Column(String(20))       # easy/medium/hard
    question = Column(Text)               # 题面
    reference_answer = Column(Text)       # 参考答案
    key_points = Column(JSONB)            # 采分点 ["要点1", "要点2"]
    tags = Column(JSONB)                  # 标签 ["GIL", "并发"]
    embedding = Column(Vector(1024))      # ★ pgvector 向量列
    embedding_text = Column(Text)         # 用于生成向量的原始文本
    source = Column(String(20))           # manual/imported/ai_generated
    use_count = Column(Integer, default=0)
    is_active = Column(Boolean, default=True)
    created_by = Column(Integer, ForeignKey("admins.id"))
```

### 2.2 向量化流程

```python
# app/services/backoffice/question_bank_service.py

async def embed_question(self, question_id: int):
    """单题向量化"""
    question = await self.get(question_id)
    
    # 1. 拼接 embedding_text（题面 + 参考答案）
    embedding_text = f"{question.question}\n{question.reference_answer or ''}"
    
    # 2. 调用 DashScope 生成 1024维向量
    embedding = await embed_text(embedding_text)
    
    # 3. 更新数据库
    question.embedding = embedding
    question.embedding_text = embedding_text
    await self.db.commit()
```

### 2.3 向量检索流程

```python
# app/services/backoffice/question_bank_service.py

async def retrieve_questions(
    self,
    query_text: str,
    position_tag: str = None,
    difficulty: str = None,
    top_k: int = 20,
    min_score: float = 0.7
):
    """语义检索题目"""
    # 1. 查询文本向量化
    query_embedding = await embed_text(query_text)
    
    # 2. 构建查询 - pgvector cosine_distance
    # cosine_distance = 1 - cosine_similarity
    # 所以 score = 1 - distance
    stmt = (
        select(
            QuestionBank,
            (1 - QuestionBank.embedding.cosine_distance(query_embedding)).label("score")
        )
        .where(QuestionBank.is_active == True)
        .where(QuestionBank.embedding.isnot(None))
    )
    
    # 3. 可选过滤条件
    if position_tag:
        stmt = stmt.where(QuestionBank.position_tag == position_tag)
    if difficulty:
        stmt = stmt.where(QuestionBank.difficulty == difficulty)
    
    # 4. 按相似度排序 + Top-K
    stmt = stmt.order_by(text("score DESC")).limit(top_k)
    
    # 5. 过滤低分结果
    results = [(q, score) for q, score in results if score >= min_score]
    
    return results
```

### 2.4 面试出题完整链路

```python
# app/services/client/interview_service.py

async def start_interview(self, user_id, resume_id, target_position, difficulty, total_questions):
    """启动面试 - RAG出题核心流程"""
    
    # 1. 构造检索query（岗位 + 简历技能）
    resume = await self.get_resume(resume_id)
    skills = resume.parsed_content.get("skills", [])
    query = f"{target_position} {' '.join(skills)}"
    
    # 2. 第一次RAG召回
    candidates = await question_bank_service.retrieve_questions(
        query_text=query,
        position_tag=target_position,
        difficulty=difficulty,
        top_k=settings.QUESTION_BANK_TOP_K  # 20
    )
    
    # 3. 分支处理
    if len(candidates) >= total_questions * settings.QUESTION_BANK_RECALL_FACTOR:
        # 候选充足 → AI从候选中选题并微调
        questions = await ai_service.select_and_adapt_questions(
            candidates, total_questions, target_position
        )
    elif len(candidates) > 0:
        # 候选不足 → 以现有题为种子，AI补全
        questions = await ai_service.generate_with_seeds(
            candidates, total_questions, target_position
        )
    else:
        # 无候选 → 纯AI生成（兜底）
        questions = await ai_service.generate_questions(
            target_position, difficulty, total_questions
        )
    
    # 4. 创建面试记录
    interview = Interview(
        user_id=user_id,
        resume_id=resume_id,
        target_position=target_position,
        difficulty=difficulty,
        total_questions=total_questions,
        questions_data=questions,  # JSON存储
        status="in_progress"
    )
```

### 2.5 关键配置参数

```python
# app/core/config.py
DASHSCOPE_API_KEY = "sk-..."
KNOWLEDGE_EMBEDDING_MODEL = "text-embedding-v3"   # 阿里云DashScope模型
KNOWLEDGE_EMBEDDING_DIM = 1024                     # 向量维度
QUESTION_BANK_MIN_SCORE = 0.7                      # 相似度阈值（低于此分不用）
QUESTION_BANK_RECALL_FACTOR = 2                    # 召回倍数（需要N题则召回2N）
QUESTION_BANK_TOP_K = 20                           # 最大召回数量
```

### 2.6 数据库索引

```sql
-- 迁移文件: d1e2f3a4b5c6_add_knowledge_base_tables.py

-- 启用 pgvector 扩展
CREATE EXTENSION IF NOT EXISTS vector;

-- 题库 HNSW 索引
CREATE INDEX idx_question_bank_embedding 
ON question_bank 
USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);

-- 知识库 HNSW 索引
CREATE INDEX idx_knowledge_chunks_embedding 
ON knowledge_chunks 
USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);
```

---

## 三、知识库 RAG 详解（辅助）

### 3.1 数据模型

```python
# app/models/knowledge.py
class KnowledgeDocument(Base):
    __tablename__ = "knowledge_documents"
    
    id = Column(Integer, primary_key=True)
    title = Column(String(200))
    file_name = Column(String(200))
    file_url = Column(String(500))
    file_type = Column(String(20))        # pdf/txt/md/docx
    category = Column(String(50))         # python/java/vue/system_design
    tags = Column(JSONB)                  # ["GIL", "异步"]
    chunk_count = Column(Integer, default=0)
    status = Column(String(20))           # pending/indexing/indexed/failed
    is_active = Column(Boolean, default=True)
    uploaded_by = Column(Integer, ForeignKey("admins.id"))

class KnowledgeChunk(Base):
    __tablename__ = "knowledge_chunks"
    
    id = Column(Integer, primary_key=True)
    document_id = Column(Integer, ForeignKey("knowledge_documents.id", ondelete="CASCADE"))
    chunk_index = Column(Integer)
    content = Column(Text)                # 文本块内容
    embedding = Column(Vector(1024))      # ★ pgvector 向量列
    metadata_ = Column(JSONB)             # {page: 1, position: "start"}
```

### 3.2 文档摄入流程

```python
# app/services/backoffice/knowledge_service.py

async def ingest_document(self, doc_id: int, file_bytes: bytes, file_type: str):
    """文档摄入完整流程"""
    
    # 1. 文本提取（支持多格式）
    text = self._extract_text(file_bytes, file_type)
    # PDF → pdfplumber提取
    # TXT/MD → 直接decode
    # DOCX → python-docx提取
    
    # 2. 文本分块
    from langchain_text_splitters import RecursiveCharacterTextSplitter
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=500,       # 每块500字符
        chunk_overlap=50,     # 50字符重叠
        separators=["\n\n", "\n", "。", ".", " ", ""]
    )
    chunks = splitter.split_text(text)
    
    # 3. 批量向量化（DashScope，每批25条）
    embeddings = await embed_texts([c for c in chunks])
    
    # 4. 存入数据库
    for i, (chunk, embedding) in enumerate(zip(chunks, embeddings)):
        db_chunk = KnowledgeChunk(
            document_id=doc_id,
            chunk_index=i,
            content=chunk,
            embedding=embedding
        )
        self.db.add(db_chunk)
    
    # 5. 更新文档状态
    doc.status = "indexed"
    doc.chunk_count = len(chunks)
    await self.db.commit()
```

### 3.3 Embedding 封装

```python
# app/services/common/embedding.py

from dashscope import TextEmbedding

def get_embeddings():
    """单例 DashScope Embedding 实例"""
    return DashScopeEmbeddings(
        model=settings.KNOWLEDGE_EMBEDDING_MODEL,  # text-embedding-v3
        dashscope_api_key=settings.DASHSCOPE_API_KEY
    )

async def embed_text(text: str) -> list[float]:
    """单文本向量化"""
    embeddings = get_embeddings()
    return await embeddings.aembed_query(text)

async def embed_texts(texts: list[str]) -> list[list[float]]:
    """批量向量化（自动分批，每批25条）"""
    embeddings = get_embeddings()
    all_results = []
    batch_size = 25
    for i in range(0, len(texts), batch_size):
        batch = texts[i:i+batch_size]
        results = await embeddings.aembed_documents(batch)
        all_results.extend(results)
    return all_results

# 同步版本（供Celery Worker使用，因为Celery不支持async）
def embed_text_sync(text: str) -> list[float]:
    embeddings = get_embeddings()
    return embeddings.embed_query(text)

def embed_texts_sync(texts: list[str]) -> list[list[float]]:
    embeddings = get_embeddings()
    all_results = []
    for i in range(0, len(texts), 25):
        batch = texts[i:i+25]
        results = embeddings.embed_documents(batch)
        all_results.extend(results)
    return all_results
```

### 3.4 Celery 异步任务

```python
# app/schedule/jobs/knowledge_tasks.py

@celery_app.task(bind=True, max_retries=3)
def ingest_document_task(self, doc_id: int):
    """异步文档摄入（支持重试）"""
    try:
        # 同步执行（Celery Worker环境）
        knowledge_service.ingest_document_sync(doc_id)
    except Exception as exc:
        # 重试间隔：60s, 120s, 180s
        self.retry(exc=exc, countdown=60 * (self.request.retries + 1))

@celery_app.task
def batch_embed_questions_task(question_ids: list[int]):
    """批量题目向量化"""
    question_bank_service.batch_embed_sync(question_ids)

@celery_app.task
def reindex_all_questions_task():
    """全量重建题库索引"""
    question_bank_service.reindex_all_sync()
```

---

## 四、RAG 评分流程（题库RAG的核心价值）

```python
# app/services/client/ai_service.py

async def evaluate_answer(self, question_data: dict, user_answer: str):
    """基于题库标准的AI评分"""
    
    prompt = f"""你是一位专业面试官，请评估候选人的回答。

## 面试题目
{question_data['question']}

## 参考答案
{question_data['reference_answer']}

## 采分点
{json.dumps(question_data['key_points'], ensure_ascii=False)}

## 候选人回答
{user_answer}

## 评分要求
请从以下维度评分（1-10分）：
1. 知识准确性：是否覆盖了采分点中的核心概念
2. 回答完整性：是否全面覆盖了参考答案的要点
3. 表达清晰度：逻辑是否清晰、表述是否专业
4. 深度与扩展：是否有超出参考答案的深入理解

请返回JSON格式：
{{"score": 8, "feedback": "...", "missed_points": ["未提到..."]}}
"""
    
    # 流式返回评分结果
    async for chunk in self._chat_stream(prompt):
        yield chunk
```

**关键设计决策**：评分不是让LLM自由打分，而是注入了 `reference_answer` 和 `key_points` 作为评分标尺，显著提升评分一致性。

---

## 五、面试话术准备

### "RAG 的实现原理？"

> "我的RAG分三步：第一步是离线准备，管理员录入题目后，把题面和参考答案拼接成embedding_text，通过DashScope text-embedding-v3生成1024维向量，存入PostgreSQL的pgvector字段，建了HNSW索引。第二步是在线检索，面试发起时，根据目标岗位和简历技能构造检索query，向量化后用cosine_distance做近似搜索，召回Top-20相关题。第三步是结果使用，把召回的题目连同参考答案和采分点一起注入评分Prompt，保证评分有据可依。"

### "为什么用 pgvector 而不是 Milvus/Pinecone？"

> "三个原因：第一，题库规模在几千到几万级，pgvector的HNSW索引完全够用，不需要专门的向量数据库；第二，向量和业务数据在同一个库里，可以在一次SQL中同时做向量搜索和条件过滤（比如按岗位、难度筛选），不需要跨库join；第三，运维成本低，不需要额外维护一套向量数据库集群。"

### "chunk 策略怎么选的？"

> "我用了RecursiveCharacterTextSplitter，chunk_size=500、overlap=50。500字是因为embedding模型对500字以内的文本效果最好，太长信息会被稀释，太短上下文不完整。50字overlap保证分块边界处的语义不会断裂。分隔符优先按段落切，然后按句子，最后按字符。"

### "题目不够怎么办？"

> "我设计了三级策略：第一级，如果RAG召回的候选题大于等于需要题数的2倍（RECALL_FACTOR=2），就让AI从候选中精选并微调表述；第二级，如果有部分候选但不够，就把现有题作为'种子'，AI参考种子风格补全剩余题目；第三级，如果完全没有召回（比如新岗位没有题库），就纯AI生成作为兜底。这样保证任何情况下面试都能正常进行。"

### "HNSW 索引原理？"

> "HNSW是一种多层图结构的近似最近邻索引。底层是完整的近邻图，每往上一层跳跃性越大、节点越少。搜索时从顶层开始，快速定位到目标区域，然后逐层下沉做精细搜索。它的特点是构建慢（需要建图），但查询极快（O(log N)），很适合我们这种'写少读多'的题库场景。关键参数是m=16（每个节点的边数）和ef_construction=64（构建时的搜索宽度）。"
