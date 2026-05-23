# AgentForge — AI Agent Factory & Deployment Platform

![MiMo Powered](https://img.shields.io/badge/Powered%20by-MiMo%20v2.5--pro-6d28d9?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Templates](https://img.shields.io/badge/Templates-24-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Live-brightgreen?style=for-the-badge)

> Browse, customize, and deploy production-ready AI agents in seconds. From template to live URL in one click.

**🌐 Live Demo:** [dovilo.github.io/AgentForge](https://dovilo.github.io/AgentForge/)

---

## What is AgentForge?

AgentForge is an **AI agent factory and deployment platform** powered by Xiaomi MiMo v2.5-pro. Instead of building agents from scratch, users browse a curated template library, customize behavior through a visual configurator, and deploy to production with one click.

### The Problem

Building production-ready AI agents requires:
- Deep knowledge of prompt engineering and tool integration
- Infrastructure setup (servers, scaling, monitoring, auth)
- Weeks of iteration to get reliable behavior

### The Solution

AgentForge compresses this to **seconds**:
1. **Browse** — 24 pre-built agent templates across 8 categories
2. **Configure** — Visual sliders for personality, reasoning depth, tools
3. **Deploy** — One click → unique URL + REST API endpoint + WebSocket stream
4. **Monitor** — Real-time analytics: requests, tokens, latency, cost

---

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     AgentForge Platform                       │
├──────────────┬──────────────┬────────────────────────────────┤
│  Template    │  Config      │  Deployment                    │
│  Gallery     │  Engine      │  Orchestrator                  │
│              │              │                                │
│  ┌────────┐  │  ┌────────┐  │  ┌──────────────────────────┐  │
│  │24 pre- │  │  │Visual  │  │  │  Container Orchestration │  │
│  │built   │──┼──│sliders,│──┼──│  per-agent isolation     │  │
│  │agents  │  │  │toggles │  │  │  auto-scaling (1-100)    │  │
│  └────────┘  │  └────────┘  │  └──────────────────────────┘  │
├──────────────┴──────────────┴────────────────────────────────┤
│  MiMo v2.5-pro Reasoning Engine                              │
│  Chain-of-Thought │ JSON Mode │ 128K Context │ Tool Calling  │
├──────────────────────────────────────────────────────────────┤
│  Analytics │ Rate Limiting │ API Gateway │ Auth               │
└──────────────────────────────────────────────────────────────┘
```

---

## 24 Agent Templates

| Category | Templates | Use Case |
|----------|-----------|----------|
| 🔍 Research | Research Analyst, Summarizer | Deep web research, document summarization |
| 💻 Code | Code Reviewer, Doc Generator | Automated code review, API documentation |
| 📊 Data | Data Analyst, Forecast Engine | Data visualization, time series forecasting |
| ✍️ Content | Content Writer, Ad Copywriter | SEO content, high-conversion ad copy |
| 🛡️ Security | Security Auditor | Smart contract & API security analysis |
| 🔗 DeFi | DeFi Monitor, Yield Optimizer | Position tracking, cross-chain yield farming |
| 🤖 Support | Support Agent | Customer support with knowledge base |
| 🧠 General | Summarizer, Research Analyst | Multi-purpose reasoning agents |

---

## Features

- **🎯 Template Library** — 24 pre-built, MiMo-optimized agent templates
- **🎨 Visual Configurator** — Customize personality, tools, memory, reasoning depth
- **🚀 One-Click Deploy** — Unique URL + REST API + WebSocket per agent
- **📊 Live Analytics** — Request volume, token usage, latency, cost tracking
- **🔄 Auto-Scaling** — Scale 1-100 instances based on traffic
- **🛡️ Rate Limiting** — Built-in API key auth, request validation, abuse protection
- **🌐 Multi-Model** — MiMo v2.5-pro primary, fallback to other models
- **📱 Responsive** — Works on desktop and tablet

---

## Quick Start

```bash
# Clone
git clone https://github.com/dovilo/AgentForge.git
cd AgentForge

# Open in browser (static site)
open index.html

# Or serve locally
python3 -m http.server 8080
# → http://localhost:8080
```

No build step. No dependencies. Just open and go.

---

## API Reference

### Deploy Agent

```http
POST /api/v1/agents/deploy
Content-Type: application/json

{
  "template": "research-analyst",
  "name": "my-research-agent",
  "config": {
    "model": "mimo-v2.5-pro",
    "temperature": 0.7,
    "max_tokens": 4096,
    "memory": true,
    "tools": ["web_search", "pdf_reader"]
  },
  "scaling": { "min": 1, "max": 10 }
}
```

### Response

```json
{
  "agent_id": "af_r3s_7x9k2m",
  "url": "https://agentforge.dev/af_r3s_7x9k2m",
  "api_endpoint": "https://api.agentforge.dev/v1/af_r3s_7x9k2m",
  "status": "deploying",
  "eta_seconds": 3
}
```

### Query Agent

```http
POST /api/v1/{agent_id}/chat
Content-Type: application/json

{
  "message": "Analyze the security of this smart contract...",
  "stream": true
}
```

---

## How AgentForge Compares

| Feature | AgentForge | HuggingFace | Replicate | LangServe |
|---|---|---|---|---|
| Pre-built Agent Templates | ✅ 24 | ❌ | ❌ | ❌ |
| Visual Configurator | ✅ | ❌ | ❌ | ❌ |
| One-Click Deploy | ✅ | ❌ | ✅ | ❌ |
| Built-in MiMo Reasoning | ✅ | ❌ | ❌ | ❌ |
| Auto-Scaling | ✅ | ❌ | ✅ | ❌ |
| Real-Time Analytics | ✅ | ❌ | ❌ | ❌ |
| Rate Limiting & Auth | ✅ | ❌ | ❌ | ❌ |
| Unique Agent URLs | ✅ | ❌ | ❌ | ❌ |
| Zero Infrastructure | ✅ | ❌ | ✅ | ❌ |

---

## License

MIT License — see [LICENSE](LICENSE)

---

**Built with 🏭 by [dovilo](https://github.com/dovilo) · Powered by Xiaomi MiMo v2.5-pro**
