# Agent 规划书

> 本文档记录岗位匹配 Agent 的设计目标、实现方案与收敛版说明，供面试讲解和后续迭代参考。

---

## 一、Agent 背景与目标

### 1.1 问题背景

项目核心链路是「简历解析 → 面试」，但中间缺少一个关键环节：  
**候选人看完简历解析结果，不知道该去面哪个岗位。**

传统做法是让用户手动填表选岗位，但这忽略了：
- 候选人对自己的技术方向可能认知不准确
- 不同岗位有不同的面试侧重点和难度
- 简历中的项目经历和技能可以更精准地与岗位匹配

### 1.2 Agent 目标

设计一个岗位匹配 Agent，能够：
1. 自主读取候选人简历，提炼技术画像
2. 与系统中的岗位模板库做智能匹配
3. 输出推荐岗位、推荐理由、缺失技能、下一步建议
4. 直接启动专项模拟面试（端到端闭环）

### 1.3 为什么用 Agent 而不是单一 Prompt？

| 方案 | 缺点 |
|------|------|
| 单一大 Prompt | LLM 输出不稳定；岗位库更新需修改 Prompt；无法调试中间步骤 |
| 规则脚本 | 匹配逻辑僵硬；无法理解技能语义（如「Django = Python 后端」） |
| **Tool Calling Agent** | 每步有据可查；工具可独立测试；工作流清晰可调试；结果可解释 ✅ |

---

## 二、Agent 架构设计

### 2.1 技术选型

| 组件 | 选择 | 理由 |
|------|------|------|
| Agent 框架 | LangChain `create_tool_calling_agent` | 成熟的 Tool Calling 实现；支持 OpenAI Function Calling 协议 |
| LLM | DeepSeek（通过 ChatOpenAI 包装） | 支持 OpenAI 兼容协议；性价比高；Function Calling 能力稳定 |
| 执行器 | `AgentExecutor` | 支持 `max_iterations`、`handle_parsing_errors`、`return_intermediate_steps` |
| 工具接口 | LangChain `@tool` 装饰器 | 自动从 docstring 提取工具描述，供 LLM 决策使用 |

### 2.2 Agent 工作流（5 步工具调用）

```
用户输入：「我的简历 ID 是 {resume_id}，请帮我做岗位匹配」
           │
           ▼
Step 1：get_parsed_resume(resume_id)
  → 从数据库读取已解析的结构化简历
  → 返回：name, education, skills, projects, target_position 等
           │
           ▼
Step 2：build_candidate_profile(parsed_resume)
  → 调用 DeepSeek 提炼候选人画像
  → 返回：experience_level, primary_stack, secondary_stack,
           project_directions, strong_points, weak_points, position_hints
           │
           ▼
Step 3：match_positions(candidate_profile, top_n=3)
  → 从数据库读取所有启用的岗位模板
  → 本地算法计算匹配分：核心技能(60%) + 次要技能(15%) + 项目方向(10%) + position_hints(15%)
  → 返回：Top 3 推荐岗位（含 match_score, reasons, missing_skills）
           │
           ▼
Step 4：get_position_interview_focus(position_tag)
  → 读取 Top 1 岗位的面试方向配置
  → 返回：focus_topics, recommended_difficulty, recommended_question_count
           │
           ▼
Step 5（可选，由 LLM 根据用户意愿决定）：start_mock_interview(resume_id, position_tag)
  → 调用 InterviewService.start_interview()
  → 复用题库 RAG 出题流程
  → 返回：interview_id, first_question, total_questions
           │
           ▼
最终输出：结构化 JSON（候选人画像 + 推荐岗位 + 面试方向 + 下一步建议）
```

### 2.3 系统 Prompt 设计要点

系统 Prompt 承担两个核心职责：

**职责 1：工作流约束**
```
# 工作流程（严格按此顺序调用工具）
1. 调用 get_parsed_resume 获取候选人简历
2. 把上一步返回的 parsed_resume 传给 build_candidate_profile
3. 把画像传给 match_positions，匹配 Top 3 推荐岗位
4. 对推荐 Top 1 的岗位调用 get_position_interview_focus
5. 综合所有工具结果，输出最终的结构化推荐 JSON
```

**职责 2：输出格式约束**
- 最终输出必须是纯 JSON（不包 markdown 代码块）
- JSON 结构固定：`candidate_profile` / `recommended_positions` / `top_position_focus` / `next_actions`

---

## 三、工具详细设计

### 工具 1：get_parsed_resume

```python
@tool
async def get_parsed_resume(resume_id: int) -> dict:
    """根据简历 ID 获取候选人的结构化简历信息"""
```

- **输入**：简历数据库主键 ID
- **输出**：`{ resume_id, user_id, target_position, parsed_resume }`
- **防御逻辑**：检查简历是否存在、状态是否为 `completed`
- **DB 会话**：工具内部自管，使用 `get_session_local()` 上下文管理器

### 工具 2：build_candidate_profile

```python
@tool
async def build_candidate_profile(parsed_resume: dict) -> dict:
    """基于结构化简历提炼候选人画像"""
```

- **输入**：来自工具 1 的 `parsed_resume` 字段
- **实现**：调用 `AIService._chat()` + `AIService._extract_json()`
- **输出字段**：
  - `experience_level`：campus / junior / mid / senior
  - `primary_stack`：核心技术栈（≤ 8 个）
  - `secondary_stack`：次要技术栈
  - `project_directions`：项目方向标签
  - `strong_points`：3 条具体优势
  - `weak_points`：3 条具体不足
  - `position_hints`：候选岗位标签（python_backend / vue_frontend 等）

### 工具 3：match_positions

```python
@tool
async def match_positions(candidate_profile: dict, top_n: int = 3) -> dict:
    """基于候选人画像，从岗位模板库匹配最适合的岗位"""
```

- **输入**：来自工具 2 的画像字典
- **实现**：本地算法（不调用 LLM），计算速度快、结果稳定

**匹配算法：**
```python
def _calculate_match_score(profile, template):
    core_score = 核心技能匹配率  # 权重 0.6
    nice_score = 次要技能匹配率  # 权重 0.15
    project_score = 项目方向重合率  # 权重 0.1
    hints_bonus = 0.15 if template.position_tag in profile["position_hints"] else 0
    score = min(1.0, core_score*0.6 + nice_score*0.15 + project_score*0.1 + hints_bonus)
```

### 工具 4：get_position_interview_focus

```python
@tool
async def get_position_interview_focus(position_tag: str) -> dict:
    """根据岗位标签返回推荐面试方向和参数"""
```

- **输入**：岗位标签（如 `python_backend`）
- **输出**：`{ focus_topics, recommended_difficulty, recommended_question_count, recommended_query_keywords }`
- **数据来源**：`position_template` 表的配置字段

### 工具 5：start_mock_interview

```python
@tool
async def start_mock_interview(
    resume_id: int,
    position_tag: str,
    difficulty: Optional[str] = None,
    total_questions: Optional[int] = None,
) -> dict:
    """根据指定的简历和岗位启动专项模拟面试"""
```

- **调用时机**：用户在 Agent 推荐结果中选定岗位后
- **实现**：复用 `InterviewService.start_interview()`，与普通面试流程完全一致
- **输出**：`{ interview_id, position_tag, first_question, total_questions }`

---

## 四、AgentExecutor 配置说明

```python
_agent_executor = AgentExecutor(
    agent=agent,
    tools=POSITION_AGENT_TOOLS,
    verbose=True,                    # 终端打印每步推理过程，便于调试
    max_iterations=10,               # 最多 10 轮工具调用，防止死循环
    handle_parsing_errors=True,      # LLM 输出格式错误时自动重试
    return_intermediate_steps=True,  # 返回中间步骤供前端可视化
)
```

| 参数 | 值 | 说明 |
|------|-----|------|
| `max_iterations` | 10 | 防止 Agent 陷入循环；5 步正常流程最多用 6-7 次 |
| `handle_parsing_errors` | True | DeepSeek 偶尔输出格式异常时自动重试，提升稳定性 |
| `return_intermediate_steps` | True | 前端展示「Agent 正在...」的执行过程动画 |
| `verbose` | True | 开发/调试时便于排查工具调用顺序问题 |

---

## 五、输出格式设计

Agent 最终输出固定 JSON 结构：

```json
{
  "candidate_profile": {
    "experience_level": "campus",
    "primary_stack": ["Python", "FastAPI", "Vue3"],
    "secondary_stack": ["Redis", "Docker"],
    "project_directions": ["AI应用开发", "Web后端"],
    "strong_points": ["AI 工程化经验", "全栈开发能力", "项目完整度高"],
    "weak_points": ["缺少分布式系统经验", "Java 生态薄弱", "无生产环境经验"]
  },
  "recommended_positions": [
    {
      "position_tag": "python_backend",
      "title": "Python 后端工程师（实习）",
      "match_score": 0.82,
      "reasons": ["具备 FastAPI、SQLAlchemy 等核心技能", "候选人画像与该岗位方向一致"],
      "missing_skills": ["Celery 进阶", "微服务架构"]
    }
  ],
  "top_position_focus": {
    "position_tag": "python_backend",
    "focus_topics": ["FastAPI 异步机制", "数据库设计", "Redis 应用", "系统设计基础"],
    "recommended_difficulty": "easy",
    "recommended_question_count": 8
  },
  "next_actions": [
    "建议进入「Python 后端实习」专项面试，重点复习 FastAPI 异步原理和数据库事务",
    "补充 Celery 异步任务使用经验，可在项目中添加批处理功能",
    "学习基础微服务概念（服务注册、API Gateway），提升架构设计能力"
  ]
}
```

---

## 六、收敛版设计说明

> 收敛版 = 项目当前稳定运行的版本，经过以下几轮迭代收敛而来。

### 6.1 迭代历程

**v0（草稿）：单一 Prompt 方案**
- 把简历和所有岗位模板一次性塞进 Prompt，让 LLM 直接输出推荐
- 问题：岗位模板 token 量大，上下文超限；LLM 推荐理由不可解释；岗位库更新需改 Prompt

**v1：引入工具调用，但工具顺序不稳定**
- 把数据库操作拆成工具，但 LLM 会跳步（直接从简历跳到推荐岗位，不调用画像工具）
- 修复：在系统 Prompt 中添加「严格按此顺序」指令，并配置 `max_iterations=10`

**v2（收敛版）：当前方案**
- 匹配算法本地化（工具 3 不调用 LLM，只用规则算分），消除这一步的随机性
- 系统 Prompt 明确规定每步传参格式，减少 LLM 自由发挥
- 输出 JSON 结构固定，后端用 `AIService._extract_json()` 鲁棒解析

### 6.2 已知局限与后续优化方向

| 局限 | 原因 | 优化方向 |
|------|------|----------|
| 工具 2（画像提炼）有随机性 | LLM 生成，每次略有差异 | 降低 temperature（已设 0.3）；或改用固定规则提炼 |
| 岗位模板需管理员维护 | 数据来源依赖后台配置 | 接入爬虫 / 行业岗位数据自动同步 |
| 工具 5 是可选步骤 | Agent 可能不触发面试启动 | 在前端增加「一键启动面试」按钮，主动传参绕过 Agent 判断 |
| 无记忆（无 Memory） | Agent 每次从零开始 | 引入 LangChain ConversationBufferMemory 支持多轮对话 |

---

## 七、工程化注意事项

### 7.1 工具内部自管 DB Session

LangChain `@tool` 无法接入 FastAPI 的依赖注入（`Depends`），因此每个工具内部自己创建 DB session：

```python
async with get_session_local()() as db:
    resume = await db.get(Resume, resume_id)
```

### 7.2 单例模式（懒加载）

LLM 和 AgentExecutor 使用单例模式，避免每次请求重复初始化：

```python
_llm: ChatOpenAI | None = None
def get_llm() -> ChatOpenAI:
    global _llm
    if _llm is None:
        _llm = ChatOpenAI(...)
    return _llm
```

### 7.3 错误透传

工具调用失败时，返回 `{"error": "..."}` 而不是抛出异常，让 LLM 把错误信息透传到最终输出的 `next_actions` 字段，避免整个 Agent 崩溃。

### 7.4 中间步骤摘要（防止响应过大）

`return_intermediate_steps=True` 会返回完整工具输出，直接返回前端会导致响应体过大。Service 层做了摘要处理：

```python
steps_summary.append({
    "tool": tool_name,
    "input_preview": str(tool_input)[:200],   # 截断到 200 字符
    "output_preview": str(observation)[:200],  # 截断到 200 字符
})
```

---

## 八、面试讲解口述模版

> 「Agent 这块我用的是 LangChain 的 Tool Calling Agent。  
> 整体分 5 步：先读简历，然后让 AI 提炼候选人画像，再用本地算法从岗位模板库里算匹配分，返回 Top 3 推荐岗位，最后拿 Top 1 的岗位配置参数直接启动专项面试。  
> 
> 我刻意把岗位匹配这步做成本地算法而不是让 LLM 直接推荐，因为本地算法结果稳定可复现，也便于解释推荐理由（"你有 FastAPI 技能，与 Python 后端岗位核心技能匹配"）。  
> 
> 系统 Prompt 会严格规定工作流顺序，防止 LLM 跳步；配置了 max_iterations=10 防死循环，handle_parsing_errors=True 让输出格式错误时自动重试。  
> 
> 最终输出是固定结构的 JSON，后端有鲁棒的 JSON 提取函数，兼容 LLM 可能带的 markdown 代码块或前后解释文字。」
