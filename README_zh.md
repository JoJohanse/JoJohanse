## Hi there 👋 我是 JoJohanse

> 🌐 语言：**中文**（本文件）· [English](./README.md)

> 🎯 Focusing · 📍 Shanghai / Asia (UTC+08:00)
>
> *Bravo bravo Mi Amigo.*
>
> 我主要折腾 **AI Agent / LLM Infra、情感驱动的量化、以及 Crypto × AI**：让纯文本模型能“看图”、让 Agent 能安全地“花钱”、让舆情能进回测。

### 🔭 我在做什么

- **⏱️ [agent-time-estimate](https://github.com/JoJohanse/agent-time-estimate)** — 为 AI Agent 任务估算「agent 耗时」而非「人日」
  `Python · 零第三方依赖`
  单一分布模型统一刻画墙钟时间、token 成本与人工审批闸门：LLM 推理、工具延迟、重试长尾与上下文压缩都汇入同一份估算；支持带多 worker 资源约束的 DAG 任务图；输出 P50 / P90 / P95 与 token 成本。
- **🧠 [hermes-kairos](https://github.com/JoJohanse/hermes-kairos)** — 主动性对话运行时：让 agent 主动*开启*对话，而不只是应答
  `TypeScript · Node.js · 零运行时依赖 · vitest`
  以 [hermes-agent](https://github.com/NousResearch/hermes-agent) 原生插件形态交付：两段式门控（守卫规则 → 确定性评分 → LLM SKIP 否决）+ 与对话事件联动的情绪引擎，决定 agent 何时主动开口。双语 README（English / 中文）。
- **📈 [EmoQunt](https://github.com/JoJohanse/EmoQunt)** — 情感驱动的 A 股 / 美股量化回测平台（77 commits，⭐最多）
  `Python · FastAPI · backtrader · Vue3 + TS · ECharts · LangGraph`
  双市场成本模型、情绪过滤策略（防未来函数）、策略对比 / 因子分析、Vue3 SPA + Jinja2 双前端、AI 投资助手（ReAct + SSE）。
- **👁️ [VisionRouter](https://github.com/JoJohanse/VisionRouter)** — 给任意纯文本 LLM 加上视觉能力
  `JavaScript · Node.js`
  本地代理：检测请求中的图片 → 调视觉模型转成文字描述 → 替换原图后转发给主力文本模型。OpenAI / Anthropic 双路径同格式直通，视觉与文本模型可来自不同供应商。
- **🔀 [mimo-vision-router](https://github.com/JoJohanse/mimo-vision-router)** — VisionRouter 的 mimo 实现
  `PowerShell`
  检测到图片 → 调 `mimo-v2.5` 提取描述 → 替换为文字 → 转发给 `mimo-v2.5-pro`。
- **💳 [Wafa](https://github.com/JoJohanse/Wafa)** — 能让 AI Agent 自己持有的 EVM 钱包（Agent Skill 形态）
  `Python · web3.py · eth-account`
  创建/导入钱包、查 ETH / ERC-20 余额、本地签名转账；内置策略引擎（单笔限额 / 日累计 / 频率 / 白名单 / kill-switch），转账前自动拦截；V3 加密 keystore + 哈希链审计日志（181 个测试）。
- **🤖 小工具 & 实验**：[NovelCatcher](https://github.com/JoJohanse/NovelCatcher)（JS）、[wecom_Bot](https://github.com/JoJohanse/wecom_Bot)（企业微信 + Dify + Flask）、[pelican-bicycle-benchmark](https://github.com/JoJohanse/pelican-bicycle-benchmark)（各大 LLM 的 SVG 生成能力 benchmark）。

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

| 方向 | 常用的东西 |
| --- | --- |
| LLM / Agent | LangChain · LangGraph ReAct + SSE · MCP Server · OpenAI / Anthropic 兼容代理 · Prompt / Profile 路由 |
| Quant | backtrader 自定义成本模型 · akshare / Tushare / baostock / yfinance 多源回退 · 情绪因子 · PostgreSQL + Redis 缓存 |
| Frontend | Vue3 + TS + Vite + Element Plus + ECharts + Pinia · Jinja2 + Bootstrap 5 |
| Crypto | EVM（ETH / Base / Polygon）· EIP-1559 / EIP-55 · V3 keystore（scrypt） |

### 📌 代表项目

| 项目 | 一句话 | 语言 |
| --- | --- | --- |
| [agent-time-estimate](https://github.com/JoJohanse/agent-time-estimate) | 按「agent 耗时」而非「人日」估算 agent 工作：墙钟 P50/P90/P95 + token 成本 | Python |
| [hermes-kairos](https://github.com/JoJohanse/hermes-kairos) | 主动性对话内核 + hermes-agent 插件：让 agent 先开口 | TypeScript |
| [EmoQunt](https://github.com/JoJohanse/EmoQunt) | 舆情 + 回测 + 因子 + AI 助手的一站式 Web 量化平台 | Python |
| [VisionRouter](https://github.com/JoJohanse/VisionRouter) | 纯文本模型的外挂“眼睛”，跨供应商图文代理 | JavaScript |
| [mimo-vision-router](https://github.com/JoJohanse/mimo-vision-router) | mimo 版图文路由：看图 → 转文字 → 转发 | PowerShell |
| [Wafa](https://github.com/JoJohanse/Wafa) | 带策略引擎和审计链的 Agent 加密钱包 Skill | Python |

### 🌱 也在学习 / 摆弄

Fork + 学习向：`hermes-agent`（会成长的 Agent）、`oh-my-opencode-slim`（多 Agent 编排）、`BettaFish`（多 Agent 舆情助手）、`MiroFish`（群体智能预测）、`LangAlpha`（Claude Code for Finance）、`minimind-v`（1 小时从 0 训 26M VLM）、`micro-GPT-For_Learning`、以及早期的 `medicalDB / textemotion / rainfall / FaceLowLight`。

### 📫 Find me

- GitHub：[@JoJohanse](https://github.com/JoJohanse)（23 repos，Python / TypeScript / JavaScript / PowerShell 为主）
- 时区：Asia/Shanghai，中文 / English 都可交流
- 想聊：Agent 落地、LLM 工具链、多模态代理、量化回测、Agent 安全支付——欢迎开 Issue / PR 交流 ✨

<!--
**JoJohanse/JoJohanse** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.
-->
