## Hi there 👋 I'm JoJohanse

> 🌐 Language: **English** (this file) · [中文](./README_zh.md)

> 🎯 Focusing · 📍 Shanghai / Asia (UTC+08:00)
>
> *Bravo bravo Mi Amigo.*
>
> I mostly hack on **AI Agents / LLM Infra, sentiment-driven quant, and Crypto × AI**: giving text-only models "eyes", letting agents "spend money" safely, and bringing sentiment signals into backtests.

### 🔭 What I'm building

- **⏱️ [agent-time-estimate](https://github.com/JoJohanse/agent-time-estimate)** — estimate agent-hours instead of person-days for AI-agent tasks
  `Python · zero third-party deps`
  One distribution model covering wall-clock time, token cost and human approval gates: LLM inference, tool latency, retry tails and compaction all feed the same estimate; DAG task graphs with multi-worker resource constraints; outputs P50 / P90 / P95 plus token cost.
- **🧠 [hermes-kairos](https://github.com/JoJohanse/hermes-kairos)** — a proactive-conversation runtime: an agent that *starts* conversations instead of only answering
  `TypeScript · Node.js · zero runtime deps · vitest`
  Ships as a native [hermes-agent](https://github.com/NousResearch/hermes-agent) plugin: a two-stage gate (guardrails → deterministic score → LLM with SKIP veto) and an emotion engine coupled to conversation events decide *when* the agent should reach out first. Bilingual README (EN / 中文).
- **📈 [EmoQunt](https://github.com/JoJohanse/EmoQunt)** — sentiment-driven backtesting platform for A-shares / US stocks (77 commits, ⭐ most-starred)
  `Python · FastAPI · backtrader · Vue3 + TS · ECharts · LangGraph`
  Dual-market cost models, sentiment-filtered strategies (no look-ahead), strategy comparison / factor analysis, Vue3 SPA + Jinja2 dual frontends, and an AI investment assistant (ReAct + SSE).
- **👁️ [VisionRouter](https://github.com/JoJohanse/VisionRouter)** — give any text-only LLM vision
  `JavaScript · Node.js`
  A local proxy: detect images in requests → caption them with a vision model → replace images with text → forward to your main text model. OpenAI / Anthropic paths pass through natively, and vision and text models can come from different providers.
- **🔀 [mimo-vision-router](https://github.com/JoJohanse/mimo-vision-router)** — a mimo-flavored VisionRouter
  `PowerShell`
  Image detected → describe it with `mimo-v2.5` → substitute text for the image → forward to `mimo-v2.5-pro`.
- **💳 [Wafa](https://github.com/JoJohanse/Wafa)** — an EVM wallet an AI agent can own, shipped as an Agent Skill
  `Python · web3.py · eth-account`
  Create / import wallets, check ETH / ERC-20 balances, sign locally and transfer; a built-in policy engine (per-tx cap / daily cumulative / rate limit / whitelist / kill-switch) blocks out-of-policy transfers before signing; V3 encrypted keystore + hash-chained audit log (181 tests).
- **🤖 Toys & experiments**: [NovelCatcher](https://github.com/JoJohanse/NovelCatcher) (JS), [wecom_Bot](https://github.com/JoJohanse/wecom_Bot) (WeCom + Dify + Flask), [pelican-bicycle-benchmark](https://github.com/JoJohanse/pelican-bicycle-benchmark) (SVG-generation benchmark across major LLMs).

### 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Vue](https://img.shields.io/badge/Vue3-4FC08D?logo=vuedotjs&logoColor=white)
![backtrader](https://img.shields.io/badge/backtrader-8A2BE2)
![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=nodedotjs&logoColor=white)
![web3.py](https://img.shields.io/badge/web3.py-F16822?logo=ethereum&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C)
![ECharts](https://img.shields.io/badge/ECharts-AA344D?logo=apacheecharts&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

| Area | What I reach for |
| --- | --- |
| LLM / Agent | LangChain · LangGraph ReAct + SSE · MCP Server · OpenAI / Anthropic compatible proxying · Prompt / Profile routing |
| Quant | backtrader custom cost models · akshare / Tushare / baostock / yfinance multi-source fallback · sentiment factors · PostgreSQL + Redis cache |
| Frontend | Vue3 + TS + Vite + Element Plus + ECharts + Pinia · Jinja2 + Bootstrap 5 |
| Crypto | EVM (ETH / Base / Polygon) · EIP-1559 / EIP-55 · V3 keystore (scrypt) |

### 📌 Featured projects

| Project | In one line | Language |
| --- | --- | --- |
| [agent-time-estimate](https://github.com/JoJohanse/agent-time-estimate) | Estimate agent-hours (not person-days) for agent work: wall-clock P50/P90/P95 + token cost | Python |
| [hermes-kairos](https://github.com/JoJohanse/hermes-kairos) | Proactive-conversation kernel + hermes-agent plugin: agents that start conversations first | TypeScript |
| [EmoQunt](https://github.com/JoJohanse/EmoQunt) | All-in-one web quant platform: sentiment + backtest + factors + AI assistant | Python |
| [VisionRouter](https://github.com/JoJohanse/VisionRouter) | An add-on "pair of eyes" for text-only models, cross-provider image-text proxy | JavaScript |
| [mimo-vision-router](https://github.com/JoJohanse/mimo-vision-router) | mimo image routing: see image → turn into text → forward | PowerShell |
| [Wafa](https://github.com/JoJohanse/Wafa) | Agent crypto wallet Skill with policy engine and audit chain | Python |

### 🌱 Also learning / tinkering

Forks and study notes: `hermes-agent` (an agent that grows with you), `oh-my-opencode-slim` (multi-agent orchestration), `BettaFish` (multi-agent sentiment assistant), `MiroFish` (swarm-intelligence forecasting), `LangAlpha` (Claude Code for Finance), `minimind-v` (train a 26M VLM from scratch in 1 hour), `micro-GPT-For_Learning`, plus early ones like `medicalDB / textemotion / rainfall / FaceLowLight`.

### 📫 Find me

- GitHub: [@JoJohanse](https://github.com/JoJohanse) (23 repos, mostly Python / TypeScript / JavaScript / PowerShell)
- Timezone: Asia/Shanghai, happy to chat in English / 中文
- Up for talking about: shipping agents, LLM tooling, multimodal proxies, quant backtesting, safe agent payments — feel free to open an Issue / PR ✨

<!--
**JoJohanse/JoJohanse** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.
-->
