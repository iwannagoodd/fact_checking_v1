# 贡献指南

感谢你有意向为 ClaimeAI 做出贡献！🎉

本指南将帮助你开始参与项目开发。请花几分钟阅读以下内容。

---

## 📚 目录

1. [行为准则](#-行为准则)
2. [开发环境设置](#-开发环境设置)
3. [架构概览](#-架构概览)
4. [提交代码流程](#-提交代码流程)
5. [代码规范](#-代码规范)
6. [测试指南](#-测试指南)
7. [贡献类型](#-贡献类型)
8. [Need Help?](#-需要帮助)

---

## 🤝 行为准则

本项目采用 [Contributor Covenant](https://www.contributorcovenant.org/) 行为准则。

请阅读 [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md) 以了解我们的社区标准。

---

## 🛠️ 开发环境设置

### 1. Fork 并克隆仓库

```bash
# Fork 本仓库后克隆到你的本地
git clone https://github.com/YOUR_USERNAME/claime-ai.git
cd claime-ai

# 添加上游仓库
git remote add upstream https://github.com/original/claime-ai.git
```

### 2. 安装依赖

```bash
# 安装 Node.js 依赖
pnpm install

# 安装 Python 依赖 (在 agent 目录)
cd apps/agent
poetry install
```

### 3. 配置环境变量

```bash
# 复制环境示例文件
cp .env.example .env

# 编辑 .env 添加必要的 API keys
# 至少需要配置 OPENAI_API_KEY 和 TAVILY_API_KEY
```

### 4. 验证安装

```bash
# 启动开发服务器
pnpm dev

# 访问 http://localhost:3000 验证是否正常工作
```

### 5. 设置 Git Hooks (可选)

```bash
# 安装 pre-commit hooks (如果有配置)
pnpm prepare
```

---

## 🏗️ 架构概览

### 项目结构

```
claime-ai/
├── apps/
│   ├── agent/                 # Python 后端 (LangGraph)
│   │   ├── claim_extractor/   # 声明提取模块
│   │   ├── claim_verifier/    # 声明验证模块
│   │   └── fact_checker/      # 协调器模块
│   └── web/                   # Next.js 前端
├── docs/                      # 文档
└── packages/                  # 共享包
```

### 核心组件

| 组件 | 路径 | 技术栈 |
|------|------|--------|
| Claim Extractor | `apps/agent/claim_extractor/` | LangGraph, OpenAI |
| Claim Verifier | `apps/agent/claim_verifier/` | LangGraph, Tavily |
| Fact Checker | `apps/agent/fact_checker/` | LangGraph |
| Web UI | `apps/web/` | Next.js, TypeScript |

---

## 📝 提交代码流程

### 1. 创建分支

```bash
# 确保主分支最新
git checkout main
git pull upstream main

# 创建特性分支
git checkout -b feature/your-feature-name
```

### 分支命名规范

| 类型 | 前缀 | 示例 |
|------|------|------|
| 新功能 | `feature/` | `feature/add-spanish-support` |
| Bug 修复 | `fix/` | `fix/claim-extraction-crash` |
| 文档 | `docs/` | `docs/update-api-reference` |
| 重构 | `refactor/` | `refactor/extract-validator` |
| 测试 | `test/` | `test/add-verifier-tests` |
| 性能 | `perf/` | `perf/optimize-cache-lookup` |

### 2. 进行更改

- 修改代码
- 添加/更新测试
- 更新文档

### 3. 提交更改

```bash
# 添加更改的文件
git add .

# 提交 (遵循 Conventional Commits)
git commit -m "type(scope): description"
```

### Commit Message 格式

我们采用 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Type 类型**:
- `feat`: 新功能
- `fix`: Bug 修复
- `docs`: 文档更新
- `style`: 代码格式 (不影响功能)
- `refactor`: 重构
- `perf`: 性能优化
- `test`: 测试相关
- `chore`: 构建/工具相关

**示例**:
```
feat(claim-extractor): add multi-language support

Added support for extracting claims from Spanish and French texts.

Closes #123
```

### 4. 推送并创建 PR

```bash
# 推送到远程
git push origin feature/your-feature-name

# 然后到 GitHub 创建 Pull Request
```

### 5. PR 审核流程

1. CI 检查自动运行
2. 维护者审核
3. 根据反馈进行修改
4. 审核通过后合并

---

## 💻 代码规范

### Python 代码

```bash
# 代码格式化
cd apps/agent
poetry run black .
poetry run isort .

# 类型检查
poetry run mypy .

# 运行测试
poetry run pytest
```

**Python 代码风格**:
- 遵循 [PEP 8](https://pep8.org/)
- 使用 [Black](https://github.com/psf/black) 格式化
- 添加类型注解 (Type Hints)
- 遵循 [Google Style Guide](https://google.github.io/styleguide/pyguide.html)

### TypeScript/JavaScript 代码

```bash
# 代码格式化
cd apps/web
pnpm format

# Lint 检查
pnpm lint

# 类型检查
pnpm check-types

# 运行测试
pnpm test
```

**TypeScript 代码风格**:
- 遵循 [TypeScript ESLint](https://typescript-eslint.io/)
- 使用 [Prettier](https://prettier.io/) 格式化
- 添加适当的类型注解
- 遵循函数式编程原则

### 通用规范

- 使用有意义的变量/函数命名
- 保持函数短小 (建议 < 50 行)
- 添加必要的注释
- 遵循 DRY 原则
- 错误处理要完整

---

## 🧪 测试指南

### 添加新测试

#### Python 测试

```python
# apps/agent/tests/test_claim_extractor.py
import pytest
from claim_extractor.nodes import selection_node

@pytest.mark.asyncio
async def test_selection_node_with_verifiable_claim():
    """测试选择节点处理可验证声明"""
    state = {
        "answer_text": "John is the CEO of Company X.",
        "contextual_sentences": [...]
    }
    
    result = await selection_node(state)
    
    assert len(result["selected_contents"]) > 0
    assert result["selected_contents"][0].processed_sentence == "John is the CEO of Company X."
```

运行测试：
```bash
cd apps/agent
poetry run pytest tests/test_claim_extractor.py -v
```

#### TypeScript 测试

```typescript
// apps/web/src/lib/__tests__/langgraph.test.ts
import { describe, it, expect } from 'vitest';
import { client } from '../langgraph';

describe('LangGraph Client', () => {
  it('should initialize with correct API URL', () => {
    expect(client.apiKey).toBeDefined();
  });
});
```

运行测试：
```bash
cd apps/web
pnpm test
```

### 测试覆盖率目标

| 模块 | 目标覆盖率 |
|------|-----------|
| Core Nodes | > 80% |
| Utilities | > 70% |
| API Routes | > 60% |
| UI Components | > 50% |

---

## 📦 贡献类型

### 代码贡献

- 🐛 Bug 修复
- ✨ 新功能
- ⚡ 性能优化
- 🔒 安全加固

### 文档贡献

- 📖 改进 README
- 📝 API 文档更新
- 💡 示例代码补充
- 🌍 多语言翻译

### 其他贡献

- 🧪 添加测试用例
- 🔧 工具/脚本改进
- 🎨 UI/UX 优化
- 📢 推广项目

---

## 🔍 审核清单

提交 PR 前请检查：

- [ ] 代码通过了所有测试
- [ ] 代码格式化完成
- [ ] 类型检查通过
- [ ] 添加了必要的测试
- [ ] 更新了相关文档
- [ ] Commit message 符合规范
- [ ] PR 描述清晰完整

---

## ❓ 需要帮助？

### 资源

- [技术架构文档](./TECHNICAL_ARCHITECTURE.md)
- [项目简历](./PROJECT_RESUME.md) - Skill/Multi-Agent/MCP 设计详解
- [各模块 README](./apps/agent/)
- [GitHub Issues](https://github.com/yourusername/claime-ai/issues)

### 联系方式

- **Discord**: [加入社区](https://discord.gg/your-invite)
- **Twitter**: [@Bharath_uwu](https://twitter.com/bharath_uwu)
- **邮箱**: bharathxxd@gmail.com

---

## 🙏 感谢

感谢所有为 ClaimeAI 做出贡献的开发者！

<a href="https://github.com/yourusername/claime-ai/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=yourusername/claime-ai" />
</a>

---

**Happy Coding!** 🚀
