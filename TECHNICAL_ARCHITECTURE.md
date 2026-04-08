# ClaimeAI 技术架构文档

## 1. 项目概述

ClaimeAI 是一个基于 LangGraph 实现的多智能体事实核查系统，用于验证文本的事实准确性。系统通过提取文本中的事实性声明（claims），针对每个声明进行网络证据检索和验证，最终生成详细的事实核查报告。

---

## 2. 技术栈总览

### 2.1 整体架构
```
┌─────────────────────────────────────────────────────────────┐
│                      ClaimeAI 系统                          │
├─────────────────────────────────────────────────────────────┤
│  前端 (Web)                    │  后端 (Agent)              │
│  - Next.js 15                  │  - Python 3.11+            │
│  - React 19                    │  - LangGraph               │
│  - TypeScript                  │  - LangChain               │
│  - TailwindCSS 4               │  - OpenAI API              │
│  - Drizzle ORM                 │  - Tavily Search API       │
│  - PostgreSQL (Neon)           │  - Redis (Upstash)         │
│  - Clerk 认证                  │                            │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 工具链

| 类别 | 工具 | 用途 |
|------|------|------|
| **包管理** | pnpm 10+ | 前端依赖管理 |
| **包管理** | Poetry 2.1+ | Python 依赖管理 |
| **构建工具** | Turborepo | Monorepo 构建编排 |
| **LLM 编排** | LangGraph 0.4.x | 智能体工作流编排 |
| **LLM 框架** | LangChain 0.3.x | LLM 抽象和工具链 |
| **数据库** | PostgreSQL (Neon) | 主数据库 |
| **缓存** | Redis (Upstash) | 会话和缓存 |
| **认证** | Clerk | 用户认证 |
| **部署** | Fly.io | 后端容器部署 |

---

## 3. 核心智能体架构

系统由三个核心智能体组成，采用模块化设计：

### 3.1 Claim Extractor（声明提取器）

**功能**: 从输入文本中提取可验证的事实性声明

**技术方法**: 基于 Claimify 方法论 (Metropolitansky & Larson, 2025)

**工作流程**:
```
输入文本
    ↓
[sentence_splitter] → 分割为上下文相关的句子
    ↓
[selection] → 筛选包含可验证命题的句子
    ↓
[disambiguation] → 消除歧义（代词、缩写等）
    ↓
[decomposition] → 分解为原子声明
    ↓
[validation] → 验证声明格式完整性
    ↓
输出：ValidatedClaim[]
```

**关键节点实现**:

| 节点 | 文件位置 | 功能 |
|------|----------|------|
| sentence_splitter | `nodes/sentence_splitter.py` | 使用 NLTK 进行句子分割 |
| selection | `nodes/selection.py` | LLM 判断句子是否包含可验证命题 |
| disambiguation | `nodes/disambiguation.py` | 解析代词指代和结构歧义 |
| decomposition | `nodes/decomposition.py` | 将句子分解为独立声明 |
| validation | `nodes/validation.py` | 验证声明为完整陈述句 |

**LLM 配置**:
- 模型：OpenAI GPT-4o-mini / GPT-4.1
- Temperature: 0.0 (确定性任务) / 0.2 (多完成投票)
- 多完成投票机制：`completions=3`, `min_successes=2`

---

### 3.2 Claim Verifier（声明验证器）

**功能**: 对单个声明进行事实核查，通过迭代搜索收集证据

**技术方法**: 迭代式证据检索与评估

**工作流程**:
```
ValidatedClaim
    ↓
[generate_search_query] → 生成搜索查询
    ↓
[retrieve_evidence] → 通过 Tavily API 获取证据
    ↓
[search_decision] → 判断是否需要更多证据
    ├─→ 需要：生成新查询，继续迭代
    └─→ 足够：进入评估
    ↓
[evaluate_evidence] → 综合评估所有证据
    ↓
输出：Verdict (Supported/Refuted)
```

**关键节点实现**:

| 节点 | 文件位置 | 功能 |
|------|----------|------|
| generate_search_query | `nodes/generate_search_query.py` | 生成优化搜索查询 |
| retrieve_evidence | `nodes/retrieve_evidence.py` | 调用 Tavily API 获取证据 |
| search_decision | `nodes/search_decision.py` | LLM 判断证据充分性 |
| evaluate_evidence | `nodes/evaluate_evidence.py` | 综合评估证据并给出结论 |

**迭代机制**:
- 最大迭代次数：`MAX_ITERATIONS = 3`
- 每次迭代收集证据：`NUM_EVIDENCE = 5`
- 证据评估时标记"影响性来源"(influential sources)

**搜索 API**: Tavily AI (专注于事实核查的搜索引擎)

---

### 3.3 Fact Checker（事实核查协调器）

**功能**: 协调整个事实核查流程，整合各智能体

**工作流程**:
```
输入文本
    ↓
[extract_claims] → 调用 Claim Extractor
    ↓
[dispatch_claims_for_verification] → 并行分发声明
    ↓
[claim_verifier] → 并行验证多个声明 (可并行)
    ↓
[generate_report_node] → 生成最终报告
    ↓
输出：FactCheckReport
```

**并行处理**: 使用 LangGraph 的条件边实现声明的并行验证

---

## 4. AI/NLP 技术详解

### 4.1 自然语言处理技术

#### 4.1.1 句子分割 (Sentence Splitting)
- **库**: NLTK 3.9+
- **方法**: 基于规则的句子边界检测
- **增强**: 保留上下文窗口（前后句子）

#### 4.1.2 命题提取 (Proposition Extraction)
- **理论基础**: Claimify 方法论
- **技术**: LLM-based 语义分析
- **关键能力**:
  - 区分事实性陈述与观点/解释
  - 识别隐含的可验证信息
  - 处理引用和归属

#### 4.1.3 消歧 (Disambiguation)
- **指代消解**: 解析代词（如"他"、"它"、"该公司"）
- **结构歧义**: 处理可能的多义解读
- **时间歧义**: 解析"当时"、"去年"等时间表达
- **命名实体**: 补全部分名称和缩写

#### 4.1.4 声明分解 (Claim Decomposition)
- **原子化**: 将复合声明分解为独立验证单元
- **去上下文化**: 确保每个声明可独立理解
- **方括号标注**: 添加必要的上下文信息

### 4.2 大语言模型技术

#### 4.2.1 结构化输出
```python
# 使用 Pydantic 模型定义输出结构
class EvidenceEvaluationOutput(BaseModel):
    verdict: VerificationResult
    reasoning: str
    influential_source_indices: List[int]
```

#### 4.2.2 投票机制 (Voting)
```python
# 多次调用取共识
async def process_with_voting():
    attempts = await asyncio.gather(
        *[processor(item, llm) for _ in range(completions)]
    )
    success_count = sum(1 for success, _ in attempts if success)
    if success_count >= min_successes:
        # 使用第一个成功结果
```

#### 4.2.3 Token 优化
- **证据截断**: 动态截断证据以适应 LLM 上下文窗口
- **估算方法**: `len(text) // 4` 估算 token 数

### 4.3 信息检索技术

#### 4.3.1 查询生成
- **优化策略**:
  - 包含关键实体和具体细节
  - 同时检索支持和反驳证据
  - 针对权威来源优化

#### 4.3.2 迭代搜索
- **评估 - 生成循环**: 基于已收集证据决定是否需要更多搜索
- **缺失方面追踪**: 记录需要进一步验证的维度

---

## 5. 依赖库详细列表

### 5.1 Python 依赖 (apps/agent/pyproject.toml)

| 库 | 版本 | 用途 |
|------|------|------|
| langgraph | 0.4.x | 智能体工作流编排 |
| langchain | 0.3.x | LLM 抽象框架 |
| langchain-core | 0.3.x | LangChain 核心接口 |
| langchain-openai | 0.3.x | OpenAI 集成 |
| langchain-tavily | 0.2.x | Tavily 搜索集成 |
| langchain-exa | 0.3.x | EXA 搜索集成 |
| langgraph-checkpoint-postgres | 2.0.x | PostgreSQL 状态检查点 |
| sentence-transformers | 5.0.x | 文本嵌入 |
| transformers | 4.53.x | HuggingFace 模型 |
| torch | 2.7.x | PyTorch 深度学习 |
| nltk | 3.9.x | 自然语言处理 |
| scikit-learn | 1.7.x | 机器学习工具 |
| scipy | 1.16.x | 科学计算 |
| pydantic-settings | 2.10.x | 配置管理 |
| redis | 6.2.x | Redis 客户端 |
| python-dotenv | 1.1.x | 环境变量加载 |
| uvicorn | 0.35.x | ASGI 服务器 |
| starlette | 0.22.x | Web 框架 |

### 5.2 Node.js 依赖 (apps/web/package.json)

| 库 | 版本 | 用途 |
|------|------|------|
| next | 15.4.1 | React 框架 |
| react | 19.1.x | UI 框架 |
| @langchain/langgraph-sdk | 0.0.95 | LangGraph JS SDK |
| drizzle-orm | 0.44.x | TypeScript ORM |
| @neondatabase/serverless | 1.0.x | Serverless PostgreSQL |
| @clerk/nextjs | 6.25.x | 用户认证 |
| @upstash/redis | 1.35.x | Serverless Redis |
| @ai-sdk/openai | 1.3.x | Vercel AI SDK |
| ai | 4.3.x | AI 应用框架 |
| framer-motion | 12.23.x | 动画库 |
| tailwindcss | 4.1.x | CSS 框架 |
| zustand | 5.0.x | 状态管理 |
| zod | 4.0.x | Schema 验证 |

---

## 6. 数据库架构

### 6.1 PostgreSQL Schema

```typescript
// texts 表 - 存储待核查文本
texts: {
  id: varchar(30)        // nanoID
  hash: varchar(64)      // 内容哈希（唯一）
  content: text          // 文本内容
  wordCount: varchar(10) // 字数统计
  createdAt, updatedAt   // 时间戳
}

// checks 表 - 存储核查记录
checks: {
  id: varchar(30)        // nanoID
  slug: varchar(100)     // 唯一标识符
  title: varchar(200)    // 标题
  userId: varchar(30)    // 外键 -> users.id
  textId: varchar(30)    // 外键 -> texts.id
  result: jsonb          // 核查结果（JSON）
  status: varchar(20)    // pending/processing/completed
  isPublic: boolean      // 是否公开
  completedAt: timestamp // 完成时间
  createdAt, updatedAt   // 时间戳
}

// users 表 - 用户信息（通过 Clerk 同步）
users: {
  id: varchar(30)
  externalId: varchar(255)  // Clerk 用户 ID
  email: varchar(255)
  name: varchar(255)
}
```

### 6.2 索引设计
- `checks_user_id_idx`: 按用户查询
- `checks_status_idx`: 筛选待处理任务
- `texts_hash_idx`: 内容去重

---

## 7. 部署架构

### 7.1 基础设施

```
┌─────────────────┐     ┌─────────────────┐
│   Fly.io        │     │   Vercel/       │
│   (后端容器)     │     │   其他云平台    │
│                 │     │   (前端)        │
│  - LangGraph API│     │                 │
│  - 3 个智能体图  │     │  - Next.js App  │
│  - Redis 缓存   │←───→│  - 静态资源    │
└────────┬────────┘     └────────┬────────┘
         │                       │
         │    ┌──────────────────┘
         │    │
         ▼    ▼
┌─────────────────┐     ┌─────────────────┐
│   Neon DB       │     │   Upstash       │
│   (PostgreSQL)  │     │   (Redis)       │
└─────────────────┘     └─────────────────┘
```

### 7.2 Docker 配置 (apps/agent/Dockerfile)

```dockerfile
FROM langchain/langgraph-api:3.11

# 添加本地包
ADD . /deps/agent

# 安装依赖
RUN pip install --no-cache-dir -e /deps/*

# 配置 LangGraph 图
ENV LANGSERVE_GRAPHS='{
  "claim_extractor": ".../claim_extractor/agent.py:graph",
  "claim_verifier": ".../claim_verifier/agent.py:graph",
  "fact_checker": ".../fact_checker/agent.py:graph"
}'
```

### 7.3 CI/CD (GitHub Actions)

部署流程：
1. 代码推送到 main 分支
2. GitHub Actions 触发
3. Docker 镜像构建
4. Fly.io 部署
5. 环境变量注入（API Keys）

---

## 8. API 设计

### 8.1 LangGraph API 端点

| 图名称 | 端点 | 功能 |
|--------|------|------|
| claim_extractor | `/claim_extractor/invoke` | 提取声明 |
| claim_verifier | `/claim_verifier/invoke` | 验证单个声明 |
| fact_checker | `/fact_checker/invoke` | 完整事实核查 |

### 8.2 内部 RPC 接口

```typescript
// 前端 → 后端通信
interface AgentRPC {
  runFactCheck(input: { answer: string }): Promise<FactCheckReport>;
  streamResults(runId: string): AsyncIterable<StreamEvent>;
}
```

---

## 9. 安全与认证

### 9.1 认证机制
- **提供商**: Clerk
- **同步方式**: Webhook → 数据库同步
- **API 密钥验证**: 服务端 API Key 校验

### 9.2 API 密钥管理
- OpenAI API Key: `sk-proj-` 前缀验证
- Tavily API Key: `tvly-` 前缀验证
- EXA API Key: UUID v4 格式验证

---

## 10. 性能优化策略

### 10.1 并行处理
- 声明验证阶段并行执行
- LangGraph 条件边实现动态分发

### 10.2 缓存策略
- Redis 缓存已核查结果
- 文本哈希去重避免重复处理

### 10.3 Token 优化
- 动态证据截断
- 上下文窗口管理

---

## 11. 可优化方向

### 11.1 模型层面
1. **多模型支持**: 添加对 Claude、Gemini 等模型的支持
2. **模型路由**: 根据任务复杂度自动选择模型
3. **成本优化**: 简单任务使用更便宜的模型

### 11.2 性能层面
1. **批处理**: 批量处理多个声明的嵌入计算
2. **异步优化**: 更多使用异步 I/O
3. **结果流式传输**: 实时显示部分结果

### 11.3 功能层面
1. **评估智能体**: 添加评估整体核查质量的分量
2. **多语言支持**: 支持非英语文本核查
3. **自定义来源**: 允许指定特定来源进行验证
4. **历史对比**: 对比同一声明的历史核查结果

### 11.4 用户体验
1. **进度可视化**: 实时显示核查进度
2. **可解释性**: 更详细的推理过程展示
3. **批量上传**: 支持批量文本核查

### 11.5 数据质量
1. **来源可信度评分**: 对证据来源进行可信度评估
2. **交叉验证**: 多来源交叉验证同一声明
3. **时效性检查**: 考虑信息的时间敏感性

### 11.6 架构改进
1. **消息队列**: 引入 Celery/RQ 处理长任务
2. **结果分页**: 大量声明时分页展示
3. **检查点恢复**: 支持中断后恢复核查

---

## 12. 研究基础

### 12.1 Claimify 方法论
- **论文**: Metropolitansky, D., & Larson, J. (2025)
- **核心贡献**: 声明提取和消歧的系统方法
- **实现**: 5 阶段管道（分割→选择→消歧→分解→验证）

### 12.2 SAFE (Search-Augmented Factuality Evaluator)
- **论文**: Wei, J., et al. (2024). "Long-form factuality in large language models"
- **核心思想**: 使用搜索结果验证单个声明
- **实现**: 迭代搜索 + 证据评估

---

## 13. 项目结构

```
claime-ai/
├── apps/
│   ├── agent/                    # Python 后端
│   │   ├── claim_extractor/      # 声明提取模块
│   │   │   ├── agent.py          # LangGraph 图定义
│   │   │   ├── nodes/            # 图节点实现
│   │   │   ├── config/           # 配置管理
│   │   │   ├── llm/              # LLM 配置
│   │   │   ├── prompts.py        # Prompt 模板
│   │   │   └── schemas.py        # Pydantic 数据模型
│   │   ├── claim_verifier/       # 声明验证模块
│   │   ├── fact_checker/         # 协调器模块
│   │   ├── utils/                # 共享工具函数
│   │   ├── security/             # 安全与认证
│   │   └── scripts/              # 开发脚本
│   │
│   └── web/                      # Next.js 前端
│       ├── src/
│       │   ├── app/              # App Router 页面
│       │   ├── components/       # React 组件
│       │   ├── lib/              # 工具库
│       │   │   ├── db/           # 数据库操作
│       │   │   └── langgraph.ts  # LangGraph 客户端
│       │   └── server/           # 服务端 API
│       └── public/               # 静态资源
│
├── .github/workflows/            # CI/CD 配置
└── package.json                  # Monorepo 根配置
```

---

## 14. 总结

ClaimeAI 是一个技术先进的多智能体事实核查系统，核心特点：

1. **模块化智能体设计**: 三个独立但协作的智能体
2. **基于研究方法**: 实现 Claimify 和 SAFE 方法论
3. **现代技术栈**: LangGraph + Next.js + TypeScript
4. **可扩展架构**: 易于添加新功能和模型支持
5. **生产就绪**: 完整的认证、部署和监控

系统展示了如何将学术研究转化为实际可用的事实核查工具。
