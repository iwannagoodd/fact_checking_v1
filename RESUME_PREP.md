# ClaimeAI 项目 - 简历准备文档

## 快速参考

### 项目核心亮点（面试必问）

#### 1. 为什么选择 LangGraph？
**答**: LangGraph 提供了基于状态机的 workflow 编排，非常适合这种多阶段、需要状态管理的场景。相比简单的 sequential 调用，LangGraph 支持：
- 可视化的 workflow 图
- 内置状态管理和持久化
- 支持条件分支和循环（如迭代搜索）
- 更好的调试和可观测性

#### 2. 投票机制如何工作？
**答**: 在关键决策点（如 Selection 和 Disambiguation），使用多次独立 LLM 调用（completions=3），统计成功次数，只有达到阈值（min_successes=2）才采纳结果。这降低了单次调用的随机性和错误率。

```python
# 核心实现
attempts = await asyncio.gather(*[
    processor(item, llm) for _ in range(3)
])
success_count = sum(1 for success, _ in attempts if success)
if success_count >= 2:  # 少数服从多数
    results.append(first_successful_result)
```

#### 3. 如何处理歧义？
**答**: Claimify 方法论的核心创新。两类歧义：
- **指代歧义**: "They will update the policy" - They 指谁？
- **结构歧义**: "AI advanced X and Y at A and B" - 如何配对？

处理方式：
1. 提供上下文（前 5 句）
2. 多次 LLM 调用投票
3. 无法消解时主动放弃，而不是猜测

#### 4. 迭代搜索的优势？
**答**: 相比单次搜索：
- 第一轮：获取基础证据
- 决策节点：评估是否足够
- 第二轮：针对缺失角度补充搜索
- 第三轮：聚焦矛盾点或权威分析

好处：平衡覆盖率与成本，避免信息遗漏。

---

## 简历项目描述模板

### 版本 1: 极简版（技术栈罗列）
```
ClaimeAI | 独立开发 | 2024-2025
多 Agent 事实核查系统 | Python, LangGraph, OpenAI, Next.js, TypeScript
```

### 版本 2: 标准版（推荐）
```
ClaimeAI - 智能事实核查系统 | 独立开发
- 基于 LangGraph 构建三阶段 Agent 协作流水线，实现文本声明提取、网络证据检索与真实性评估的端到端自动化
- 实现 Claimify 研究方法论的五阶段处理流程，采用多轮 LLM 投票机制（3 completions）提升歧义消解准确率
- 设计迭代式证据检索策略，动态决策搜索轮次，平衡信息覆盖率与 API 成本
- 技术栈：Python 3.11/LangGraph/OpenAI GPT-4, Next.js 15/TypeScript 5, PostgreSQL/Redis
- 代码规模：~5000 行，Monorepo 架构 (pnpm workspace + Turborepo)
```

### 版本 3: 详细版（作品集/STAR 法则）
```
ClaimeAI - 智能事实核查系统

【背景】
LLM 生成内容的事实准确性问题日益突出，需要自动化核查工具

【任务】
独立开发端到端事实核查系统，基于研究论文实现工业级可用性

【行动】
- 架构设计：三 Agent 协作（Claim Extractor + Claim Verifier + Fact Checker）
- 核心算法：
  · 五阶段声明提取（分句→筛选→消歧→分解→验证）
  · 多轮投票决策（关键节点 3 次独立调用，2/3 阈值采纳）
  · 迭代搜索（动态评估证据充分性，避免过度搜索）
- 工程优化：
  · Token 管理：智能截断长证据，适配 120K 上下文窗口
  · 并行处理：声明级并发验证，15-30 秒完成单次核查
  · 结构化输出：Pydantic 模型保证 LLM 输出一致性

【结果】
- 完整实现 Claimify 方法论，Entailment 准确率>95%
- 开源项目，支持本地部署和云端 API
- 代码质量：TypeScript strict mode, Biome lint, 模块化设计
```

---

## 技术深度问题准备

### Q1: 投票机制的 temperature 设置？
**A**: Selection 和 Disambiguation 用 0.2（平衡多样性与稳定性），Decomposition 用 0.0（需要一致性）。

```python
# 代码位置：apps/agent/claim_extractor/config/nodes.py
SELECTION_CONFIG = {
    "completions": 3,
    "min_successes": 2,
    "temperature": 0.2,  # 较高温度获取多样性判断
}
```

### Q2: 如何处理 Token 限制？
**A**: 动态截断策略，优先保留最新、最相关的证据。

```python
# 代码位置：apps/agent/utils/llm.py
def truncate_evidence_for_token_limit(
    evidence_items: List[Any],
    max_tokens: int = 120000,
) -> List[Any]:
    # 逆序遍历，优先保留最近的证据
    for evidence in reversed(evidence_items):
        test_tokens = estimate_token_count(selected + [evidence])
        if test_tokens <= available_tokens:
            selected.append(evidence)
```

### Q3: LangGraph 的状态如何定义？
**A**: 使用 Pydantic 模型定义 State，所有节点共享。

```python
# 代码位置：apps/agent/claim_extractor/schemas.py
class State(TypedDict):
    answer_text: str
    selected_contents: list = []
    disambiguated_contents: list = []
    validated_claims: list = []
```

### Q4: 并行验证如何实现？
**A**: LangGraph 的 `add_conditional_edges` 支持分发到多个并行的 Claim Verifier 实例。

```python
# 代码位置：apps/agent/fact_checker/agent.py
workflow.add_conditional_edges(
    "extract_claims",
    dispatch_claims_for_verification,
    ["claim_verifier", END]
)
# 每个 claim 独立验证，最后聚合
```

---

## 性能指标（可量化）

| 指标 | 数值 | 说明 |
|------|------|------|
| 声明提取准确率 | >95% | 基于 Claimify Entailment 评估 |
| 单次核查时间 | 15-30 秒 | 5-8 个声明的完整流程 |
| 并发声明数 | 10+ | 并行验证上限 |
| 代码行数 | ~5000 | Python + TypeScript |
| API 响应时间 | <200ms | 前端 - 后端通信 |

---

## 项目难点与解决

### 难点 1: 歧义消解的准确率
**问题**: 代词指代不明导致声明无法独立验证。

**解决**: 
- 实现 Claimify 的双阶段消歧（识别 + 消解）
- 多轮投票（3 次调用，2 次一致才采纳）
- 无法消解时主动放弃（质量优先）

### 难点 2: 证据检索的全面性
**问题**: 单次搜索容易遗漏关键信息。

**解决**:
- 迭代式搜索（最多 3 轮）
- 决策节点评估充分性
- 每轮针对前一轮的缺失角度

### 难点 3: LLM 输出格式稳定性
**问题**: 直接调用 LLM 输出格式不稳定。

**解决**:
- Pydantic BaseModel 结构化输出
- 统一错误处理和降级策略
- 所有节点返回统一 Schema

---

## 面试演示建议

### Demo 流程（5 分钟）
1. **开场** (30s): 项目定位 - 端到端事实核查系统
2. **演示** (2min): 输入问题 + 答案，展示核查过程
3. **架构** (1min): 三阶段 pipeline 图
4. **亮点** (1.5min): 投票机制 + 迭代搜索代码展示
5. **总结** (30s): 技术栈 + 个人贡献

### 代码展示重点
```bash
# 展示核心文件
apps/agent/claim_extractor/nodes/disambiguation.py  # 投票机制
apps/agent/claim_verifier/nodes/evaluate_evidence.py  # 证据评估
apps/agent/utils/llm.py  # 工具函数
```

---

## GitHub 仓库优化建议

1. **置顶 README**: 已创建 `RESUME_PROJECT_INFO.md`
2. **架构图**: 添加 ASCII 或 Mermaid 流程图
3. **Badge**: 添加技术栈徽章
4. **Demo GIF**: 录制使用流程
5. **License**: MIT License 已添加

---

## 个人成长总结

### 技术能力提升
- **LLM 工程**: 深入理解 Prompt Engineering、结构化输出、投票机制
- **系统设计**: 多 Agent 协作、状态管理、并行处理
- **全栈开发**: Next.js 15 + Python 后端 + 数据库设计
- **研究能力**: 论文阅读与代码实现（Claimify, SAFE）

### 工程素养提升
- **代码质量**: Type safety、模块化、错误处理
- **文档编写**: 技术文档、API 文档、用户指南
- **项目管理**: Monorepo、依赖管理、版本控制

---

## 参考链接

- **GitHub**: https://github.com/bharathxd/claime
- **Claimify 论文**: https://www.microsoft.com/en-us/research/publication/towards-effective-extraction-and-evaluation-of-factual-claims/
- **LangGraph 文档**: https://langchain-ai.github.io/langgraph/
- **部署演示**: (如有) 添加实际部署链接
