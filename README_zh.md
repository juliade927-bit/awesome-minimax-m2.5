# Awesome MiniMax M2.5

🧠 Awesome MiniMax M2.5 — 前沿编程 AI。高性能软件工程大语言模型。

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

---

MiniMax M2.5 是 MiniMax 公司于 2026 年 2 月发布的前沿级编程模型，基于 MoE（混合专家）架构，在软件工程基准测试上表现卓越。

## 目录

- [什么是 M2.5？](#什么是-m25)
- [性能基准](#-性能基准)
- [集成方案](#-集成方案)
  - [AI 编程助手](#ai-编程助手)
  - [IDE 插件](#ide-插件)
  - [API 提供商](#api-提供商)
- [Atlas Cloud 快速开始](#-atlas-cloud-快速开始)
- [价格对比](#-价格对比)
- [M2 系列演进](#-m2-系列演进)
- [社区资源](#-社区资源)
- [常见问题](#常见问题)

---

## 什么是 M2.5？

MiniMax M2.5 是一款前沿级编程模型，具有以下特点：

- **前沿编程性能** — SWE-bench Verified 80.2%
- **BrowseComp 领先** — 最先进的网页浏览和研究能力
- **超长上下文** — 200K+ token 上下文窗口
- **成本效益** — 相比闭源方案大幅节省成本

| 规格 | 数值 |
|------|------|
| **架构** | MoE Transformer |
| **上下文窗口** | 200,000+ tokens |
| **最大输出** | 131,072 tokens |
| **发布日期** | 2026 年 2 月 |
| **许可证** | 专有（仅 API） |
| **定价** | $0.27/M 输入, $0.95/M 输出 |

---

## 📊 性能基准

| 基准测试 | M2.5 | M2.7 | Opus 4.6 |
|----------|-------|------|-----------|
| **SWE-bench Verified** | **80.2%** | 78% | 55% |
| **SWE-Pro** | — | 56.22% | ~56% |
| **Multi SWE Bench** | — | 51.3% | — |

> 💡 M2.5 在 SWE-bench Verified 上以 80.2% 的成绩领先，超越 M2.7 和 Opus 4.6。

---

## 🔗 集成方案

### AI 编程助手

| 工具 | 描述 | 连接方式 |
|------|------|----------|
| **Claude Code** | Anthropic 的 CLI 编程助手 | 设置 ANTHROPIC_BASE_URL 到 MiniMax 端点 |
| **OpenClaw** | 开源 agent 框架 | 官方支持 — 原生集成 |
| **Codex CLI** | OpenAI 的终端助手 | 配置 base URL |
| **Grok CLI** | xAI 的终端助手 | 配置 provider |
| **OpenCode** | 开源编程助手 | 完全支持 |

### IDE 插件

| 工具 | 描述 | 连接方式 |
|------|------|----------|
| **Cursor** | AI 驱动 IDE | 覆盖 OpenAI base URL 到 api.minimax.io |
| **Cline** | VS Code AI 插件 | 通过 OpenAI 兼容 API 完全支持 |
| **Roo Code** | VS Code AI 插件 | 完全支持 |
| **Kilo Code** | VS Code AI 插件 | 完全支持 |
| **Zed** | 现代代码编辑器 | 内置模型支持 |
| **TRAE** | AI 编程助手 | 完全支持 |

### API 提供商

| 提供商 | 链接 | 价格 |
|--------|------|------|
| **Atlas Cloud** | [atlascloud.ai](https://www.atlascloud.ai) | $0.27 / $0.95 每 M tokens |
| **MiniMax Platform** | [platform.minimax.io](https://platform.minimax.io/) | $0.27 / $0.95 每 M tokens |
| **OpenRouter** | [openrouter.ai](https://openrouter.ai/minimax/minimax-m2.5) | $0.27 / $0.95 每 M tokens |
| **Ollama (本地)** | [ollama.com](https://ollama.com/library/minimax-m2.5) | 免费（自托管） |

---

## ⚡ Atlas Cloud 快速开始

[Atlas Cloud](https://www.atlascloud.ai) 通过完全托管的 OpenAI 兼容 API 提供 M2.5。300+ AI 模型，一个 API key。

- 🔌 **OpenAI 兼容** — 兼容任何 OpenAI SDK，插拔即用
- 💰 **有竞争力的价格** — $0.27/$0.95，与直接 API 相同
- 🔒 **SOC I & II 认证** | HIPAA 合规
- 🌐 **300+ 模型** — 在 M2.5、DeepSeek、GLM-5、Qwen 之间自由切换
- 🆓 **新用户免费积分**，无需信用卡

### Python

```python
from openai import OpenAI

client = OpenAI(
    api_key="your-atlas-cloud-api-key",
    base_url="https://api.atlascloud.ai/v1"
)

response = client.chat.completions.create(
    model="minimaxai/minimax-m2.5",
    messages=[
        {"role": "system", "content": "You are an expert software engineer."},
        {"role": "user", "content": "用 Python 实现一个二分查找树。"}
    ],
    temperature=0.7,
    max_tokens=4096
)

print(response.choices[0].message.content)
```

### cURL

```bash
curl https://api.atlascloud.ai/v1/chat/completions \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer your-atlas-cloud-api-key" \
    -d '{
        "model": "minimaxai/minimax-m2.5",
        "messages": [
            {"role": "user", "content": "为一个任务管理系统设计 REST API。"}
        ],
        "temperature": 0.7,
        "max_tokens": 4096
    }'
```

> 💡 [立即注册 Atlas Cloud](https://www.atlascloud.ai) — 免费积分，无需信用卡！

---

## 💰 价格对比

| 模型 | 输入 (每 M tokens) | 输出 (每 M tokens) | SWE-bench |
|------|-------------------|--------------------|-----------|
| **MiniMax M2.5** | **$0.27** | **$0.95** | **80.2%** |
| MiniMax M2.7 | $0.30 | $1.20 | 78% |
| Claude Opus 4.6 | $15.00 | $75.00 | 55% |
| GPT-5.3-Codex | — | — | 56.22% |
| GLM-5-Turbo | $1.20 | $4.00 | — |
| DeepSeek V3.2 | $0.26 | $0.38 | — |

> 💡 M2.5 以 **80.2% 的 SWE-bench Verified 分数**提供最高性能，成本仅为闭源方案的零头。

---

## 📈 M2 系列演进

| 版本 | 发布 | 核心创新 | SWE-bench Verified |
|------|------|----------|-------------------|
| M2 | 2025年10月 | 首个开源 MoE (230B/10B) | ~65% |
| M2.1 | 2025年12月 | 增强多语言编程 | ~72% |
| **M2.5** | **2026年2月** | **前沿编程，BrowseComp 领先** | **80.2%** |
| M2.7 | 2026年3月 | 🧬 自我进化，推理模型 | 78% |

---

## 🌐 社区资源

- 🌐 [MiniMax 官网](https://www.minimax.io/)
- 📄 [M2.5 公告](https://www.minimax.io/)
- 📋 [M2.5 模型页面](https://www.minimax.io/models/text/m25)
- 📚 [API 文档](https://platform.minimax.io/docs)
- 🔧 [AI 编程工具集成指南](https://platform.minimax.io/docs/guides/text-ai-coding-tools)
- 💰 [定价](https://platform.minimax.io/docs/pricing/overview)
- 📊 [Artificial Analysis: M2.5 性能](https://artificialanalysis.ai/)

---

## 常见问题

**M2.5 是开源的吗？**
不是。M2.5 是专有模型，仅通过 API 提供。更早的 M2 基模型在 [HuggingFace](https://huggingface.co/MiniMaxAI/MiniMax-M2) 上是开源的（MIT 许可证）。

**M2.5 和 M2.7 有什么区别？**
M2.5 在 SWE-bench Verified (80.2% vs 78%) 上领先，而 M2.7 在自我进化和推理任务上表现出色。M2.5 专注于前沿编程性能。

**M2.5 的上下文窗口是多大？**
M2.5 支持 200,000+ token 上下文窗口，最大输出 131,072 tokens。

---

## 贡献

欢迎贡献！请提交 Pull Request。

## 许可证

本项目采用 MIT 许可证。

---

由开源社区 ❤️ 制作
