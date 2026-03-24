# Awesome MiniMax M2.5

🧠 Awesome MiniMax M2.5 — Frontier Coding AI. High-performance LLM for software engineering.

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

**Language / 语言:** [English](./README.md) | [中文](./README_zh.md)

---

MiniMax M2.5 is a proprietary large language model focused on frontier-level coding performance, released in February 2026 by [MiniMax](https://www.minimax.io/). Built on a Mixture-of-Experts (MoE) architecture with strong performance on software engineering benchmarks.

## Table of Contents

- [What is M2.5?](#what-is-m25)
- [Performance Benchmarks](#-performance-benchmarks)
- [Integrations](#-integrations)
  - [AI Coding Agents](#ai-coding-agents)
  - [IDE Extensions](#ide-extensions)
  - [API Providers](#api-providers)
- [Quick Start with Atlas Cloud](#-quick-start-with-atlas-cloud)
- [Pricing Comparison](#-pricing-comparison)
- [M2 Series Evolution](#-m2-series-evolution)
- [Community Resources](#-community-resources)
- [FAQ](#faq)

---

## What is M2.5?

MiniMax M2.5 is a frontier-level coding model with exceptional performance on software engineering benchmarks. It features:

- **Frontier Coding Performance** — SWE-bench Verified 80.2%
- **BrowseComp Leader** — State-of-the-art web browsing and research capabilities
- **Extended Context** — 200K+ token context window
- **Cost Effective** — Significant savings vs proprietary alternatives

| Spec | Value |
|------|-------|
| **Architecture** | MoE Transformer |
| **Context Window** | 200,000+ tokens |
| **Max Output** | 131,072 tokens |
| **Release Date** | February 2026 |
| **License** | Proprietary (API only) |
| **Pricing** | $0.27/M input, $0.95/M output |

---

## 📊 Performance Benchmarks

| Benchmark | M2.5 | M2.7 | Opus 4.6 |
|-----------|------|------|-----------|
| **SWE-bench Verified** | **80.2%** | 78% | 55% |
| **SWE-Pro** | — | 56.22% | ~56% |
| **Multi SWE Bench** | — | 51.3% | — |

> 💡 M2.5 leads on SWE-bench Verified with 80.2%, outperforming both M2.7 and Opus 4.6 on this benchmark.

---

## 🔗 Integrations

### AI Coding Agents

| Tool | Description | How to Connect |
|------|-------------|----------------|
| **Claude Code** | Anthropic's CLI coding agent | Set ANTHROPIC_BASE_URL to MiniMax endpoint |
| **OpenClaw** | Open-source agent harness | Official provider — native support |
| **Codex CLI** | OpenAI's terminal agent | Configure base URL |
| **Grok CLI** | xAI's terminal agent | Configure provider |
| **OpenCode** | Open-source coding agent | Full support |

### IDE Extensions

| Tool | Description | How to Connect |
|------|-------------|----------------|
| **Cursor** | AI-powered IDE | Override OpenAI base URL to api.minimax.io |
| **Cline** | VS Code AI extension | Full support via OpenAI-compatible API |
| **Roo Code** | VS Code AI extension | Full support |
| **Kilo Code** | VS Code AI extension | Full support |
| **Zed** | Modern code editor | Built-in model support |
| **TRAE** | AI coding assistant | Full support |

### Other Tools

- **Droid** — AI development assistant
- **9router** — Universal AI router for coding tools
- **MCP (Model Context Protocol)** — Native support for web search and image understanding

### API Providers

| Provider | URL | Pricing |
|----------|-----|---------|
| **Atlas Cloud** | [atlascloud.ai](https://www.atlascloud.ai) | $0.27 / $0.95 per M tokens |
| **MiniMax Platform** | [platform.minimax.io](https://platform.minimax.io/) | $0.27 / $0.95 per M tokens |
| **OpenRouter** | [openrouter.ai](https://openrouter.ai/minimax/minimax-m2.5) | $0.27 / $0.95 per M tokens |
| **Ollama (local)** | [ollama.com](https://ollama.com/library/minimax-m2.5) | Free (self-hosted) |

---

## ⚡ Quick Start with Atlas Cloud

[Atlas Cloud](https://www.atlascloud.ai) provides M2.5 via a fully managed, OpenAI-compatible API. 300+ AI models, one API key.

- 🔌 **OpenAI-compatible** — works with any OpenAI SDK, drop-in replacement
- 💰 **Competitive pricing** — $0.27/$0.95, same as direct API
- 🔒 **SOC I & II Certified** | HIPAA Compliant
- 🌐 **300+ models** — switch between M2.5, DeepSeek, GLM-5, Qwen with one API
- 🆓 **Free credits for new users**, no credit card required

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
        {"role": "user", "content": "Implement a binary search tree in Python."}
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
            {"role": "user", "content": "Design a REST API for a task management system."}
        ],
        "temperature": 0.7,
        "max_tokens": 4096
    }'
```

### JavaScript

```javascript
import OpenAI from 'openai';

const client = new OpenAI({
    apiKey: 'your-atlas-cloud-api-key',
    baseURL: 'https://api.atlascloud.ai/v1'
});

const response = await client.chat.completions.create({
    model: 'minimaxai/minimax-m2.5',
    messages: [
        { role: 'user', content: 'Build a WebSocket server with authentication and rate limiting in Node.js.' }
    ]
});

console.log(response.choices[0].message.content);
```

> 💡 [Sign up at Atlas Cloud](https://www.atlascloud.ai) — free credits, no credit card required!

---

## 💰 Pricing Comparison

| Model | Input (per M tokens) | Output (per M tokens) | SWE-bench |
|-------|---------------------|------------------------|-----------|
| **MiniMax M2.5** | **$0.27** | **$0.95** | **80.2%** |
| MiniMax M2.7 | $0.30 | $1.20 | 78% |
| Claude Opus 4.6 | $15.00 | $75.00 | 55% |
| GPT-5.3-Codex | — | — | 56.22% |
| GLM-5-Turbo | $1.20 | $4.00 | — |
| DeepSeek V3.2 | $0.26 | $0.38 | — |

> 💡 M2.5 delivers the **highest SWE-bench Verified score (80.2%)** at a fraction of the cost of proprietary alternatives.

---

## 📈 M2 Series Evolution

| Version | Release | Key Innovation | SWE-bench Verified |
|---------|---------|---------------|---------------------|
| M2 | Oct 2025 | First open-source MoE (230B/10B) | ~65% |
| M2.1 | Dec 2025 | Enhanced multilingual coding | ~72% |
| **M2.5** | **Feb 2026** | **Frontier coding, BrowseComp leader** | **80.2%** |
| M2.7 | Mar 2026 | 🧬 Self-evolution, reasoning model | 78% |

---

## 🌐 Community Resources

- 🌐 [MiniMax Official Website](https://www.minimax.io/)
- 📄 [M2.5 Announcement](https://www.minimax.io/)
- 📋 [M2.5 Model Page](https://www.minimax.io/models/text/m25)
- 📚 [API Documentation](https://platform.minimax.io/docs)
- 🔧 [AI Coding Tools Integration Guide](https://platform.minimax.io/docs/guides/text-ai-coding-tools)
- 💰 [Pricing](https://platform.minimax.io/docs/pricing/overview)
- 📊 [Artificial Analysis: M2.5 Performance](https://artificialanalysis.ai/)
- 📊 [Benchable.ai: M2.5 Benchmarks](https://benchable.ai/)

---

## ❓ FAQ

**Is M2.5 open source?**
No. M2.5 is proprietary and available only via API. The earlier M2 base model is open source (MIT license) on [HuggingFace](https://huggingface.co/MiniMaxAI/MiniMax-M2).

**How does M2.5 compare to M2.7?**
M2.5 leads on SWE-bench Verified (80.2% vs 78%), while M2.7 excels at self-evolution and reasoning tasks. M2.5 is optimized for frontier coding performance.

**Can I use M2.5 with Claude Code or Cursor?**
Yes! Set ANTHROPIC_BASE_URL to the MiniMax or Atlas Cloud endpoint. See the [integration guide](#-integrations).

**What is the context window?**
M2.5 supports 200,000+ token context window, with max output of 131,072 tokens.

**What coding benchmarks does M2.5 excel at?**
M2.5 achieves state-of-the-art results on SWE-bench Verified (80.2%) and leads on BrowseComp, making it excellent for software engineering and research tasks.

---

## Contributing

Contributions welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License.

---

Made with ❤️ by the open-source community

[![Star History Chart](https://api.star-history.com/svg?repos=atlascloudai/awesome-minimax-m2.5&type=Date)](https://star-history.com/#atlascloudai/awesome-minimax-m2.5&Date)
