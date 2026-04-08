# ClaimeAI

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)](https://www.typescriptlang.org/)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)

**一个基于 MCP 协议的多智能体事实核查系统**

ClaimeAI 是一个生产级的事实核查平台，通过多智能体协作自动验证文本内容的 factual accuracy。系统基于 [Claimify](https://arxiv.org/abs/2501.00000) 和 [SAFE](https://arxiv.org/abs/2403.18802) 研究方法构建，提供从声明提取到证据验证的完整 pipeline。

![ClaimeAI Architecture](https://via.placeholder.com/800x400?text=ClaimeAI+Architecture+Diagram)

---

## ✨ 核心特性

### 🤖 多智能体协作
- **Claim Extractor Agent**: 基于 Claimify 方法论的 5 阶段声明提取管道
- **Claim Verifier Agent**: 迭代式证据检索与验证
- **Coordinator Agent**: 任务编排与结果聚合

### 🔧 MCP 协议集成
- 标准化的工具调用接口
- 支持工具热插拔
- 统一的资源与 Prompt 管理

### 📊 完整技术栈
- **后端**: Python 3.11+, LangGraph, LangChain, FastAPI
- **前端**: Next.js 15, React 19, TypeScript, TailwindCSS
- **数据库**: PostgreSQL (Neon), Redis (Upstash)
- **AI**: OpenAI GPT-4.x, Sentence Transformers
- **搜索**: Tavily AI API

### 🚀 生产就绪
- 完整的用户认证 (Clerk)
- 分布式部署支持 (Fly.io)
- 可观测性 (LangSmith Tracing)
- CI/CD 自动化

---

## 🏗️ 架构概览

```
┌─────────────────────────────────────────────────────────────────┐
│                         应用层                                   │
│              Web 前端  │  REST API  │  CLI 工具                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Skill 编排层                                │
│     FactCheckSkill  │  ClaimExtractSkill  │  VerifySkill        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   多智能体协作层                                 │
│     Coordinator Agent  →  Extractor Agent  →  Verifier Agent    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     MCP Server 层                                │
│    tavily_search  │  db_read/write  │  cache_get/set           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📦 快速开始

### 前置要求

| 工具 | 版本 | 安装方式 |
|------|------|----------|
| Node.js | 22+ | [nvm](https://github.com/nvm-sh/nvm) |
| pnpm | 10+ | `npm install -g pnpm` |
| Python | 3.11+ | [pyenv](https://github.com/pyenv/pyenv) |
| Poetry | 2.1+ | `curl -sSL https://install.python-poetry.org \| python3 -` |
| LangGraph CLI | latest | `pip install langgraph-cli` |

### 安装步骤

```bash
# 1. 克隆仓库
git clone https://github.com/yourusername/claime-ai.git
cd claime-ai

# 2. 安装所有依赖 (前端 + 后端)
pnpm setup:dev

# 3. 配置环境变量
cp .env.example .env
# 编辑 .env 添加你的 API keys:
# - OPENAI_API_KEY=sk-proj-...
# - TAVILY_API_KEY=tvly-...
# - LANGSMITH_API_KEY=...

# 4. 启动开发服务器
pnpm dev
```

启动后访问 [http://localhost:3000](http://localhost:3000)

---

## 📚 文档导航

| 文档 | 描述 |
|------|------|
| [📖 技术架构文档](./TECHNICAL_ARCHITECTURE.md) | 完整的技术栈、依赖库、数据库设计 |
| [📋 项目简历](./PROJECT_RESUME.md) | Skill/Multi-Agent/MCP 整合方案详解 |
| [🤝 贡献指南](./CONTRIBUTING.md) | 如何参与项目开发 |
| [📜 行为准则](./CODE_OF_CONDUCT.md) | 社区行为准则 |
| [🔒 安全策略](./SECURITY.md) | 安全漏洞报告流程 |

### 子模块文档

| 模块 | 链接 |
|------|------|
| Claim Extractor | [`apps/agent/claim_extractor/README.md`](./apps/agent/claim_extractor/README.md) |
| Claim Verifier | [`apps/agent/claim_verifier/README.md`](./apps/agent/claim_verifier/README.md) |
| Fact Checker | [`apps/agent/fact_checker/README.md`](./apps/agent/fact_checker/README.md) |

---

## 🔑 核心组件

### 1. Claim Extractor

基于 Claimify 方法论的 5 阶段声明提取管道：

```
文本 → [sentence_splitter] → [selection] → [disambiguation] 
     → [decomposition] → [validation] → ValidatedClaim[]
```

**关键能力**:
- 句子分割与上下文保留
- 可验证命题筛选
- 代词消解与指代明确化
- 原子声明分解
- 完整性验证

[查看详细文档](./apps/agent/claim_extractor/README.md)

---

### 2. Claim Verifier

迭代式证据检索与验证：

```
Claim → [generate_query] → [retrieve_evidence] → [search_decision]
       → [evaluate_evidence] → Verdict (Supported/Refuted)
```

**关键能力**:
- 智能查询生成
- Tavily API 证据检索
- 迭代搜索决策
- 证据综合评估

[查看详细文档](./apps/agent/claim_verifier/README.md)

---

### 3. Fact Checker

协调整个事实核查流程：

```
Text → [extract_claims] → [parallel_verify] → [generate_report] → Report
```

**关键能力**:
- 声明并行验证
- 结果聚合
- 结构化报告生成

[查看详细文档](./apps/agent/fact_checker/README.md)

---

## 🛠️ 开发指南

### 目录结构

```
claime-ai/
├── apps/
│   ├── agent/                 # Python 后端
│   │   ├── claim_extractor/   # 声明提取模块
│   │   ├── claim_verifier/    # 声明验证模块
│   │   ├── fact_checker/      # 协调器模块
│   │   ├── utils/             # 共享工具
│   │   ├── security/          # 安全与认证
│   │   └── scripts/           # 开发脚本
│   └── web/                   # Next.js 前端
│       ├── src/
│       │   ├── app/           # App Router
│       │   ├── components/    # React 组件
│       │   ├── lib/           # 工具库
│       │   └── server/        # 服务端 API
│       └── public/            # 静态资源
├── .github/
│   └── workflows/             # CI/CD
├── docs/                      # 文档
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
└── README.md
```

### 常用命令

```bash
# 开发环境
pnpm dev                    # 启动前后端开发服务器
pnpm dev:ext                # 包含扩展的完整开发环境
pnpm backend:dev            # 仅后端 (LangGraph)
pnpm frontend:dev           # 仅前端 (Next.js)

# 数据库
pnpm db:generate            # 生成 Drizzle schema
pnpm db:push                # 推送 schema 到数据库
pnpm db:studio              # 打开 Drizzle Studio

# 构建与部署
pnpm build                  # 构建全部
cd apps/agent && fly deploy # 部署到 Fly.io
```

---

## 🧪 测试

```bash
# 后端测试
cd apps/agent
poetry run pytest

# 前端测试
cd apps/web
pnpm test
```

---

## 📄 API 参考

### LangGraph 端点

| 图名称 | 端点 | 描述 |
|--------|------|------|
| `claim_extractor` | `POST /claim_extractor/invoke` | 提取声明 |
| `claim_verifier` | `POST /claim_verifier/invoke` | 验证单个声明 |
| `fact_checker` | `POST /fact_checker/invoke` | 完整事实核查 |

### 请求示例

```bash
curl -X POST http://localhost:3000/api/fact-check \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Your text to fact-check here",
    "context": "Optional context"
  }'
```

### 响应示例

```json
{
  "answer": "Your text to fact-check here",
  "claims_verified": 5,
  "verified_claims": [
    {
      "claim_text": "...",
      "result": "Supported",
      "reasoning": "...",
      "sources": [...]
    }
  ],
  "summary": "Fact-check complete. 3 supported, 2 refuted.",
  "timestamp": "2026-04-08T12:00:00Z"
}
```

---

## 🗂️ 数据库 Schema

### 核心表

```typescript
// texts - 存储待核查文本
texts: { id, hash, content, wordCount, createdAt }

// checks - 存储核查记录
checks: { id, slug, title, userId, textId, result, status, isPublic }

// users - 用户信息 (Clerk 同步)
users: { id, externalId, email, name }
```

[查看完整 Schema](./apps/web/src/lib/db/schema/check.ts)

---

## 🔐 认证与授权

本项目使用 [Clerk](https://clerk.com) 进行用户认证：

- 用户注册/登录
- Session 管理
- Webhook 同步到数据库

### 环境变量

```env
# 必需配置
OPENAI_API_KEY=sk-proj-...
TAVILY_API_KEY=tvly-...
LANGSMITH_API_KEY=...

# 数据库
DATABASE_URL=postgresql://...
REDIS_URL=redis://...

# 认证
CLERK_SECRET_KEY=...
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=...
```

---

## 🚀 部署

### Fly.io 部署

```bash
cd apps/agent
fly launch --name claime-agent
fly deploy
```

### 环境变量

部署时需配置以下环境变量：
- `OPENAI_API_KEY`
- `TAVILY_API_KEY`
- `LANGSMITH_API_KEY`
- `DATABASE_URL`
- `REDIS_URL`

---

## 📊 可观测性

本项目集成 [LangSmith](https://smith.langchain.com) 进行追踪：

- Trace 查看
- Debug 调试
- 性能监控
- Token 使用统计

---

## 🤝 贡献

我们欢迎各种形式的贡献！

### 开始贡献

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

### 开发设置

详见 [CONTRIBUTING.md](./CONTRIBUTING.md)

### 需要帮助的领域

- 🌍 多语言支持
- 🧪 单元测试覆盖
- 📱 移动端适配
- 🔌 更多 MCP 工具集成

---

## 📜 许可证

本项目采用 [MIT 许可证](./LICENSE) - 详见 LICENSE 文件

---

## 🙏 致谢

本研究/项目实现基于以下学术工作：

- **Claimify**: Metropolitansky, D., & Larson, J. (2025). *Claimify: A methodology for extracting and disambiguating factual claims*. Microsoft Research.
- **SAFE**: Wei, J., et al. (2024). *Long-form factuality in large language models*. arXiv:2403.18802.

感谢以下开源项目：
- [LangChain](https://github.com/langchain-ai/langchain)
- [LangGraph](https://github.com/langchain-ai/langgraph)
- [Tavily AI](https://tavily.com/)
- [OpenAI](https://openai.com/)
- [Clerk](https://clerk.com/)
- [Neon](https://neon.tech/)
- [Upstash](https://upstash.com/)

---

## 📬 联系方式

- **作者**: [@Bharath_uwu](https://twitter.com/bharath_uwu)
- **邮箱**: bharathxxd@gmail.com
- **Issue Tracker**: [GitHub Issues](https://github.com/yourusername/claime-ai/issues)

---

## 🗺️ 路线图

### v0.2 (当前迭代)
- [x] MCP 协议集成
- [x] 多智能体协作框架
- [x] Skill 抽象层设计
- [ ] 评估 Agent 实现
- [ ] 批量核查支持

### v0.3 (计划中)
- [ ] 公开 API 服务
- [ ] 多语言支持
- [ ] 自定义来源配置
- [ ] 历史对比功能

### v1.0 (愿景)
- [ ] 浏览器扩展
- [ ] 实时事实核查
- [ ] 社区贡献来源库
- [ ] 移动端应用

---

<div align="center">

**Made with ❤️ for a more factual internet**

[![Star History](https://api.star-history.com/svg?repos=yourusername/claime-ai&type=Date)](https://star-history.com/#yourusername/claime-ai&Date)

</div>
