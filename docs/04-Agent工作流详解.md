# 04 - Agent 工作流详解

> 本文档详解岗位匹配 Agent 的设计思路、5步工具链、代码实现和面试要点。

---

## 一、Agent 架构概览

```mermaid
flowchart TD
    A[用户选择已解析简历] --> B[POST /api/v1/position-agent/match]
    B --> C[创建 LangChain Agent<br/>ChatOpenAI + Tool Calling]
    
    C --> D[Agent 自主决策执行]
    
    D --> T1[Tool 1: get_parsed_resume<br/>读取结构化简历]
    T1 --> T2[Tool 2: build_candidate_profile<br/>AI提炼候选人画像]
    T2 --> T3[Tool 3: match_positions<br/>数据库查岗位 + 打分匹配]
    T3 --> T4[Tool 4: get_position_interview_focus<br/>获取推荐岗位的面试重点]
    T4 --> T5[Tool 5: start_mock_interview<br/>启动模拟面试（可选）]
    
    T4 --> E[输出结构化推荐结果<br/>推荐岗位 + 匹配度 + 差距 + 建议]
    E --> F[返回前端展示]
```

---

## 二、核心设计决策

### 为什么用 Tool Calling 而不是一个大 Prompt？

| 方案 | 优点 | 缺点 |
|------|------|------|
| 一个大Prompt | 简单、调用少 | 结果不稳定、不可调试、信息太多容易幻觉 |
| **Tool Calling Agent** | 每步可观测、结果稳定、可调试 | 实现复杂、调用多 |

**选择 Tool Calling 的理由**：
1. **可观测性**：每步工具调用的输入输出都可记录，便于debug
2. **结果稳定性**：拆分任务后每步的prompt更短更聚焦，减少幻觉
3. **可扩展性**：新增工具（如技能测试、薪资查询）只需加一个tool
4. **数据隔离**：匹配打分用代码逻辑（确定性），不依赖LLM数学能力

---

## 三、Agent 服务实现

### 3.1 Agent 创建与编排

```python
# app/services/client/position_agent_service.py

from langchain_openai import ChatOpenAI
from langchain.agents import create_tool_calling_agent, AgentExecutor
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

def get_llm():
    """使用 DeepSeek（OpenAI兼容API）"""
    return ChatOpenAI(
        model=settings.DEEPSEEK_MODEL,
        api_key=settings.DEEPSEEK_API_KEY,
        base_url="https://api.deepseek.com/v1",
        temperature=0.3,  # 低温度保证稳定性
    )

SYSTEM_PROMPT = """你是一位专业的职业规划顾问和面试指导专家。

你的任务是帮助候选人分析简历、匹配合适的岗位方向，并给出面试准备建议。

## 工作流程（必须严格按顺序执行）：

1. 首先调用 get_parsed_resume 获取候选人的结构化简历数据
2. 然后调用 build_candidate_profile 构建详细的候选人画像
3. 接着调用 match_positions 进行岗位匹配分析
4. 对匹配度最高的岗位，调用 get_position_interview_focus 获取面试重点
5. 最后综合所有信息，输出完整的推荐结果

## 输出格式要求：
请以结构化JSON格式输出最终推荐结果，包含：
- candidate_profile: 候选人画像摘要
- recommended_positions: 推荐岗位列表（Top 3）
- capability_gaps: 能力差距分析
- study_suggestions: 学习建议
"""

async def run_agent(resume_id: int, db):
    """执行岗位匹配Agent"""
    llm = get_llm()
    
    # 注入数据库session到工具中
    tools = get_agent_tools(resume_id, db)
    
    # 创建 Prompt 模板
    prompt = ChatPromptTemplate.from_messages([
        ("system", SYSTEM_PROMPT),
        ("human", f"请为简历ID={resume_id}的候选人进行岗位匹配分析"),
        MessagesPlaceholder(variable_name="agent_scratchpad"),
    ])
    
    # 创建 Tool Calling Agent
    agent = create_tool_calling_agent(llm, tools, prompt)
    
    # 执行器（设置最大迭代防止死循环）
    executor = AgentExecutor(
        agent=agent,
        tools=tools,
        verbose=True,           # 打印中间步骤
        max_iterations=10,      # 最多10次工具调用
        return_intermediate_steps=True,  # 返回中间结果
    )
    
    # 执行
    result = await executor.ainvoke({"input": f"resume_id={resume_id}"})
    
    return {
        "output": result["output"],
        "intermediate_steps": result["intermediate_steps"]  # 用于前端Debug面板
    }
```

### 3.2 五个工具定义

```python
# app/services/client/position_agent_tools.py

from langchain_core.tools import tool

# ============ Tool 1: 获取已解析简历 ============
@tool
def get_parsed_resume(resume_id: int) -> str:
    """获取候选人的结构化简历数据。
    
    Args:
        resume_id: 简历ID
    
    Returns:
        结构化简历内容（JSON字符串），包含：姓名、技能、工作经历、项目经验、教育背景
    """
    resume = db.query(Resume).get(resume_id)
    return json.dumps(resume.parsed_content, ensure_ascii=False)


# ============ Tool 2: 构建候选人画像 ============
@tool
def build_candidate_profile(parsed_resume: str) -> str:
    """基于结构化简历，提炼候选人画像。
    
    分析维度：
    - 核心技术栈（分主力/熟悉/了解三级）
    - 经验层级（初级/中级/高级）
    - 项目方向（后端/前端/全栈/AI/数据等）
    - 优势和不足
    
    Args:
        parsed_resume: 结构化简历JSON字符串
    
    Returns:
        候选人画像分析结果
    """
    # 调用 DeepSeek 分析简历，输出结构化画像
    prompt = f"""请分析以下简历，输出候选人画像：
    {parsed_resume}
    
    请输出JSON：
    {{
        "core_skills": {{"expert": [], "familiar": [], "basic": []}},
        "experience_level": "junior/mid/senior",
        "direction": "backend/frontend/fullstack/ai",
        "strengths": [],
        "weaknesses": [],
        "years_of_experience": 3
    }}
    """
    return ai_service.chat_sync(prompt)


# ============ Tool 3: 匹配岗位 ============
@tool
def match_positions(candidate_profile: str) -> str:
    """将候选人画像与系统岗位模板进行匹配打分。
    
    匹配维度（加权）：
    - 核心技能匹配度 (40%)
    - 项目方向匹配 (30%)
    - position_hints 强匹配 (15%)
    - 经验匹配度 (15%)
    
    Args:
        candidate_profile: 候选人画像JSON字符串
    
    Returns:
        岗位匹配结果（Top 3），含匹配度和推荐理由
    """
    profile = json.loads(candidate_profile)
    
    # 从数据库获取所有活跃岗位模板
    templates = db.query(PositionTemplate).filter(
        PositionTemplate.is_active == True
    ).all()
    
    results = []
    for tpl in templates:
        # 多维度打分
        skill_score = calculate_skill_match(profile["core_skills"], tpl.required_skills)  # 40%
        direction_score = calculate_direction_match(profile["direction"], tpl.direction)  # 30%
        hint_score = calculate_hint_match(profile, tpl.position_hints)                    # 15%
        exp_score = calculate_experience_match(profile["years_of_experience"], tpl.min_experience)  # 15%
        
        total_score = (
            skill_score * 0.4 +
            direction_score * 0.3 +
            hint_score * 0.15 +
            exp_score * 0.15
        )
        
        results.append({
            "position_tag": tpl.position_tag,
            "position_name": tpl.name,
            "match_score": round(total_score, 2),
            "detail_scores": {
                "skill_match": skill_score,
                "direction_match": direction_score,
                "hint_match": hint_score,
                "experience_match": exp_score
            },
            "recommendation_reason": generate_reason(profile, tpl, total_score)
        })
    
    # 按总分排序，取Top 3
    results.sort(key=lambda x: x["match_score"], reverse=True)
    return json.dumps(results[:3], ensure_ascii=False)


# ============ Tool 4: 获取岗位面试重点 ============
@tool
def get_position_interview_focus(position_tag: str) -> str:
    """获取指定岗位的面试重点方向和准备建议。
    
    Args:
        position_tag: 岗位标签（如 python_backend, java_backend）
    
    Returns:
        该岗位的面试重点、高频考点、准备建议
    """
    template = db.query(PositionTemplate).filter(
        PositionTemplate.position_tag == position_tag
    ).first()
    
    return json.dumps({
        "position_name": template.name,
        "interview_focus": template.interview_focus,
        "key_topics": template.key_topics,
        "common_questions": template.common_questions,
        "preparation_tips": template.preparation_tips
    }, ensure_ascii=False)


# ============ Tool 5: 启动模拟面试 ============
@tool
def start_mock_interview(position_tag: str, difficulty: str = "medium") -> str:
    """为候选人启动针对推荐岗位的模拟面试。
    
    Args:
        position_tag: 目标岗位标签
        difficulty: 难度（easy/medium/hard）
    
    Returns:
        面试启动结果（面试ID）
    """
    interview = interview_service.start_interview_sync(
        user_id=current_user_id,
        resume_id=current_resume_id,
        target_position=position_tag,
        difficulty=difficulty,
        total_questions=5
    )
    return json.dumps({"interview_id": interview.id, "status": "started"})
```

---

## 四、匹配算法详解

### 4.1 评分维度

```mermaid
pie title 岗位匹配权重分配
    "核心技能匹配" : 40
    "项目方向匹配" : 30
    "Position Hints" : 15
    "经验匹配度" : 15
```

### 4.2 计算逻辑

| 维度 | 权重 | 计算方式 |
|------|------|----------|
| 核心技能匹配 | 40% | 候选人expert技能 ∩ 岗位required_skills / 岗位required_skills |
| 项目方向匹配 | 30% | 方向完全匹配=1.0，相近=0.5，不匹配=0.1 |
| Position Hints | 15% | 岗位hints关键词在候选人画像中的命中率 |
| 经验匹配度 | 15% | 经验年限 >= 要求 = 1.0，差1年=0.7，差2年+=0.3 |

### 4.3 示例

```json
{
  "position_tag": "python_backend",
  "position_name": "Python后端开发工程师",
  "match_score": 0.82,
  "detail_scores": {
    "skill_match": 0.9,       // Python/FastAPI/PostgreSQL 都匹配
    "direction_match": 1.0,   // 方向完全一致
    "hint_match": 0.6,        // 部分hints命中
    "experience_match": 0.7   // 经验略低于要求
  },
  "recommendation_reason": "候选人Python技术栈匹配度高，有FastAPI实战经验..."
}
```

---

## 五、前端 Agent 展示

```javascript
// ai-interview-frontend/src/views/PositionMatch.vue

// Agent 调用（3分钟超时）
const matchResult = await positionAgentApi.matchPositions({
  resume_id: selectedResume.id
})

// 展示内容
// 1. 候选人画像卡片
// 2. 推荐岗位列表（带匹配度环形图）
// 3. 能力差距分析
// 4. 学习建议
// 5. "开始面试"按钮（跳转到面试页）
// 6. Debug面板（展示Agent中间步骤）
```

---

## 六、面试话术准备

### "Agent 和普通链式调用的区别？"

> "普通链式调用是固定顺序：A→B→C，不管中间结果如何都按序执行。Agent有自主决策能力，它根据每步工具返回的结果决定下一步该调哪个工具。比如如果简历解析失败，Agent可以选择跳过匹配直接返回错误，而不是继续执行后续步骤。另外Agent支持重试和自我纠错，如果某个工具返回结果不符合预期，Agent可以选择重新调用或换一种方式处理。"

### "为什么拆成5个工具？"

> "三个好处：第一是可观测，每步的输入输出都可以记录和展示，前端有个Debug面板可以看到Agent的思考过程；第二是可调试，某步出问题可以单独排查，不用猜是prompt太长导致的哪部分出错；第三是结果更稳定，每步只处理一个子任务，prompt短而聚焦，不容易出现幻觉或跑偏。"

### "匹配打分怎么设计？"

> "我用了多维度加权评分。核心技能匹配占40%，因为技能是最硬性的要求；项目方向占30%，比如做过后端项目的人去应聘后端岗明显更匹配；position_hints占15%，这是每个岗位模板里管理员配的加分关键词；经验匹配占15%。之所以用代码算而不是让LLM算，是因为数值计算需要确定性，LLM的数学能力不够可靠。"

### "Agent 有什么坑？"

> "主要三个坑：
> 1. LangChain Agent有时会跳过工具直接给答案，我通过严格的System Prompt约束'必须按顺序执行所有5步'来解决；
> 2. 工具返回的长文本可能超出上下文窗口，我对每步返回做了长度限制和摘要；
> 3. Agent执行时间不确定，可能很快也可能很慢，我设了max_iterations=10防止死循环，前端设了3分钟超时。"

### "岗位模板数据从哪来？"

> "管理端维护的。每个岗位模板包含：岗位名称、标签、必备技能列表、加分项hints、经验要求、面试重点方向、高频考点。管理员可以根据实际招聘JD来配置，这样Agent的匹配结果就不是凭空推荐，而是有岗位标准可依据的。"
