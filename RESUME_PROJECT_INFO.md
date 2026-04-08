# ClaimeAI - 事实核查系统

## 项目概述

一个基于多 Agent 协作的智能事实核查平台，能够自动分解文本中的事实声明、检索网络证据、评估真实性并生成详细报告。系统采用 LangGraph 编排复杂的工作流，结合 LLM 与网络搜索 API 实现端到端的事实核查。

**在线演示**: [GitHub Repository](https://github.com/bharathxd/claime)

---

## 技术栈

### 后端 (Agent 服务)
- **核心框架**: LangGraph (基于 LangChain 的状态图编排)
- **LLM**: OpenAI GPT-4.1/4o (通过 LangChain)
- **搜索 API**: Tavily Search API, Exa AI Search
- **语言**: Python 3.11+
- **依赖管理**: Poetry
- **部署**: 支持本地 LangGraph CLI 和云端部署

### 前端 (Web 应用)
- **框架**: Next.js 15 + React 19
- **语言**: TypeScript 5.8+
- **UI 库**: Tailwind CSS 4, shadcn/ui, Framer Motion
- **状态管理**: Zustand, TanStack Query
- **认证**: Clerk Authentication
- **数据库**: PostgreSQL (Drizzle ORM), Redis (Upstash)
- **构建工具**: Turborepo (Monorepo 管理)

### 基础设施
- **Monorepo**: pnpm workspace + Turborepo
- **API**: LangGraph SDK (实时流式通信)
- **数据库迁移**: Drizzle Kit
- **代码质量**: Biome, TypeScript strict mode

---

## 核心架构

### 三阶段事实核查流水线

```
┌─────────────────────────────────────────────────────────────────────┐
│                         ClaimeAI 架构                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  输入文本 → [Claim Extractor] → 原子化声明列表                       │
│                                    ↓                                │
│                              [Claim Verifier]                        │
│                           (并行验证每个声明)                          │
│                                    ↓                                │
│  最终报告 ← [Report Generator] ← 验证结果聚合                        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 模块一：Claim Extractor (声明提取器)

基于 Claimify 研究方法论的五阶段处理流水线：

| 阶段 | 功能 | 技术亮点 |
|------|------|----------|
| **Sentence Splitter** | 文本分句 + 上下文保留 | 保留前 5 句作为上下文参考 |
| **Selection** | 事实性句子筛选 | 多轮 LLM 投票机制 (3 completions) |
| **Disambiguation** | 指代消解 | 处理代词/结构歧义，投票决策 |
| **Decomposition** | 原子化分解 | 复杂句→简单原子声明 |
| **Validation** | 质量验证 | 确保声明独立可验证 |

**关键算法亮点**：
- **投票机制**：在 Selection 和 Disambiguation 阶段使用多次 LLM 调用 + 投票决策，提升一致性
- **歧义处理**：识别两类歧义（指代歧义 + 结构歧义），无法消解时主动放弃而非猜测
- **原子化分解**：将复合声明拆解为可独立验证的最小单元

### 模块二：Claim Verifier (声明验证器)

迭代式证据检索与评估循环：

```
生成搜索查询 → 检索证据 → 决策 (继续搜索/评估) → 最终评估
     ↑                                                      │
     └────────────────── 迭代循环 ──────────────────────────┘
```

**四个核心节点**：
1. **Generate Search Query**: 将声明转换为最优搜索查询
2. **Retrieve Evidence**: 调用 Tavily/Exa API 检索网络证据
3. **Search Decision**: 动态决策是否需要更多证据（避免过度搜索）
4. **Evaluate Evidence**: 综合评估声明真伪，标注关键信息源

**技术亮点**：
- **Token 优化**：动态截断长证据列表，适配 LLM 上下文窗口
- **关键源标注**：识别并标记对决策影响最大的信息源
- **四类判定**：Supported / Refuted / Insufficient Information / Conflicting Evidence

### 模块三：Fact Checker (编排器)

统筹全局的协调层：
- 调用 Claim Extractor 提取声明
- 并行分发声明至多个 Claim Verifier 实例
- 聚合验证结果生成最终报告

---

## 关键技术亮点

### 1. 多 Agent 协作架构
- 三个独立的 LangGraph State Graph 分工协作
- 支持声明级并行验证，大幅提升处理效率
- 模块化设计便于独立测试和优化

### 2. LLM 工程最佳实践
- **结构化输出**: 所有 LLM 调用使用 Pydantic 模型保证输出格式
- **投票机制**: 关键决策点采用多次采样 + 投票，降低随机性
- **错误处理**: 统一的错误降级策略，保证系统鲁棒性

### 3. 迭代式证据检索
- 动态决策是否需要更多搜索轮次
- 平衡检索覆盖率与 API 成本
- 避免传统单次搜索的信息遗漏问题

### 4. 现代前端工程实践
- Next.js 15 App Router + Server Components
- 流式实时更新核查进度
- 响应式设计支持多端访问

---

## 核心代码示例

### LangGraph State Graph 定义

```python
from langgraph.graph import StateGraph, END
from pydantic import BaseModel

class State(BaseModel):
    answer_text: str
    selected_contents: list = []
    disambiguated_contents: list = []
    validated_claims: list = []

def create_graph() -> CompiledStateGraph:
    workflow = StateGraph(State)
    
    workflow.add_node("sentence_splitter", sentence_splitter_node)
    workflow.add_node("selection", selection_node)
    workflow.add_node("disambiguation", disambiguation_node)
    workflow.add_node("decomposition", decomposition_node)
    workflow.add_node("validation", validation_node)
    
    workflow.set_entry_point("sentence_splitter")
    workflow.add_edge("sentence_splitter", "selection")
    workflow.add_edge("selection", "disambiguation")
    workflow.add_edge("disambiguation", "decomposition")
    workflow.add_edge("decomposition", "validation")
    workflow.set_finish_point("validation")
    
    return workflow.compile()
```

### 投票机制实现

```python
async def process_with_voting(
    items: List[T],
    processor: Callable[[T, Any], Tuple[bool, Optional[R]]],
    llm: Any,
    completions: int = 3,
    min_successes: int = 2,
) -> List[Any]:
    """多轮 LLM 调用 + 投票决策"""
    results = []
    
    for item in items:
        # 并行多次调用
        attempts = await asyncio.gather(
            *[processor(item, llm) for _ in range(completions)]
        )
        
        # 统计成功次数
        success_count = sum(1 for success, _ in attempts if success)
        
        # 只有达到阈值才采纳结果
        if success_count >= min_successes:
            results.append(first_successful_result)
    
    return results
```

---

## 项目成果

### 性能指标
- **声明提取准确率**: 基于 Claimify 评估框架，Entailment 准确率 > 95%
- **处理速度**: 单次完整核查 (5-8 个声明) 约 15-30 秒
- **并行验证**: 支持同时验证 10+ 个声明

### 代码规模
- **Python 代码**: ~2000 行 (Agent 后端)
- **TypeScript 代码**: ~3000 行 (Web 前端)
- **测试覆盖**: 核心模块单元测试 + 端到端测试

---

## 面临的挑战与解决方案

| 挑战 | 解决方案 |
|------|----------|
| 代词歧义导致声明无法独立验证 | 多轮 LLM 投票消解 + 无法消解时主动放弃 |
| 复合声明难以验证 | 原子化分解为最小可验证单元 |
| 网络证据质量参差不齐 | 多源交叉验证 + 关键源标注 |
| LLM 输出格式不稳定 | Pydantic 结构化输出 + 统一错误处理 |
| 长文本超出 Token 限制 | 智能截断 + 分批处理策略 |

---

## 个人贡献

作为**独立开发者**完成：
- 完整系统架构设计与实现
- Claimify 论文方法的代码实现与优化
- 前端 UI/UX 设计与开发
- 数据库 Schema 设计与 API 定义
- 部署配置与文档编写

---

## 研究方法基础

基于两篇核心研究论文：

1. **Claimify 方法论**
   - Metropolitansky & Larson, Microsoft Research, 2025
   - "Towards Effective Extraction and Evaluation of Factual Claims"
   - [论文链接](https://www.microsoft.com/en-us/research/publication/towards-effective-extraction-and-evaluation-of-factual-claims/)

2. **SAFE (Search-Augmented Factuality Evaluator)**
   - Wei et al., Google DeepMind, 2024
   - "Long-form factuality in large language models"
   - [arXiv:2403.18802](https://arxiv.org/abs/2403.18802)

---

## 未来规划

- [ ] 添加评估 Agent 评估整体核查准确率
- [ ] 公开 API 服务部署
- [ ] 支持多语言事实核查
- [ ] 引入用户反馈循环优化模型

---

## 简历中的项目描述建议

### 精简版 (1-2 行)
> 基于 LangGraph 构建多 Agent 事实核查系统，实现文本声明提取、网络证据检索与真实性评估的端到端自动化，采用投票机制与迭代检索提升准确率。

### 标准版 (3-5 行)
> 独立开发智能事实核查平台，基于 Claimify 研究方法论设计五阶段声明提取流水线，使用 LangGraph 编排三个协作 Agent 实现并行验证。核心亮点包括多轮 LLM 投票消解歧义、迭代式证据检索、动态 Token 优化。技术栈：Python/LangGraph/OpenAI, Next.js/TypeScript, PostgreSQL/Redis。

### 详细版 (面试/作品集使用)
> 参考本文档完整内容，重点强调：
> 1. 对研究论文的理解与代码实现能力
> 2. 复杂系统架构设计能力
> 3. LLM 工程最佳实践的应用
> 4. 全栈开发能力
