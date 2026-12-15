## Hi there 👋 我是 JoJohanse

> 🌐 语言：**中文**（本文件）· [English](./README.md)

> 🎯 Focusing · 📍 Shanghai / Asia (UTC+08:00)
>
> *Bravo bravo Mi Amigo.*
>
> 我主要折腾 **AI Agent / LLM Infra、情感驱动的量化、以及 Crypto × AI**：让纯文本模型能“看图”、让 Agent 能安全地“花钱”、让舆情能进回测；最近还花了不少时间在 **VODKA 加载器上做 GTA VI 模组**，而且是带正经安装器的那种，不是只改 README。

### 🔭 我在做什么

**🤖 AI Agent / LLM Infra**

- **⏱️ [agent-time-estimate](https://github.com/JoJohanse/agent-time-estimate)** — 为 AI Agent 任务估算「agent 耗时」而非「人日」
  `Python · 零第三方依赖`
  单一分布模型统一刻画墙钟时间、token 成本与人工审批闸门：LLM 推理、工具延迟、重试长尾与上下文压缩都汇入同一份估算；支持带多 worker 资源约束的 DAG 任务图；输出 P50 / P90 / P95 与 token 成本。
- **🧠 [hermes-kairos](https://github.com/JoJohanse/hermes-kairos)** — 主动性对话运行时：让 agent 主动*开启*对话，而不只是应答
  `TypeScript · Node.js · 零运行时依赖 · vitest`
  以 [hermes-agent](https://github.com/NousResearch/hermes-agent) 原生插件形态交付：两段式门控（守卫规则 → 确定性评分 → LLM SKIP 否决）+ 与对话事件联动的情绪引擎，决定 agent 何时主动开口。双语 README（English / 中文）。
- **👁️ [VisionRouter](https://github.com/JoJohanse/VisionRouter)** — 给任意纯文本 LLM 加上视觉能力
  `JavaScript · Node.js`
  本地代理：检测请求中的图片 → 调视觉模型转成文字描述 → 替换原图后转发给主力文本模型。OpenAI / Anthropic 双路径同格式直通，视觉与文本模型可来自不同供应商。
- **🔀 [mimo-vision-router](https://github.com/JoJohanse/mimo-vision-router)** — VisionRouter 的 mimo 实现
  `PowerShell`
  检测到图片 → 调 `mimo-v2.5` 提取描述 → 替换为文字 → 转发给 `mimo-v2.5-pro`。

**🎮 游戏模组 — GTA VI × VODKA**

- **🎙️ [mandy-total-replace](https://github.com/JoJohanse/mandy-total-replace)** — GTA VI（Xbox 1.0.2.1，VODKA 加载器）全量语音替换
  `Python · PowerShell 安装器 · vicerpf`
  Lucia 的台词保留原词、原时序与口型同步，只把音色换成 Mandy。v2.0.0 全部统一到 `mandy6` 模型：35,689 条流逐条替换、相对原版归档 0 新增 / 0 删除，另有 2,190 条重放槽位修复。一键安装器在本地重建 `story000` 归档、自动备份原文件，并附带 `uninstall.ps1` 一键还原。
- **💬 [insideFM-local-zh](https://github.com/JoJohanse/insideFM-local-zh)** — GTA VI 实时中英字幕叠加层，打包成 VODKA ASI 模组
  `PowerShell · ASI 宿主（Rust）· Python runtime`
  字幕随游戏自动启停——不用手动开启动器、不注入游戏内存；游戏退出（含崩溃）时用 Windows Job Object 收掉整个进程树，不留后台残留。一次性安装器：下载上游 FishSub 发行包（校验 SHA-256）→ 打补丁 → 部署到 `mods\`。显示层做过内存重构：改用脏矩形 DIB 绘制（不再保留整屏画布副本）、修掉 GDI 字体句柄泄漏、事件队列加界、日志真正轮转、可选卸载约 5 GB 的警情库。

**📈 量化 / Crypto**

- **📈 [EmoQunt](https://github.com/JoJohanse/EmoQunt)** — 情感驱动的 A 股 / 美股量化回测平台
  `Python · FastAPI · backtrader · Vue3 + TS · ECharts · LangGraph`
  双市场成本模型、情绪过滤策略（防未来函数）、策略对比 / 因子分析、Vue3 SPA + Jinja2 双前端、AI 投资助手（ReAct + SSE）。
- **💳 [Wafa](https://github.com/JoJohanse/Wafa)** — 能让 AI Agent 自己持有的 EVM 钱包（Agent Skill 形态）
  `Python · web3.py · eth-account`
  创建/导入钱包、查 ETH / ERC-20 余额、本地签名转账；内置策略引擎（单笔限额 / 日累计 / 频率 / 白名单 / kill-switch），转账前自动拦截；V3 加密 keystore + 哈希链审计日志（181 个测试）。

**🧪 小工具 & 实验**

- **🚲 [pelican-bicycle-benchmark](https://github.com/JoJohanse/pelican-bicycle-benchmark)** — 同一个 prompt（`generate an svg of a pelican riding a bicycle`），9 家厂商 / 26 个模型，全部产出归档，方便横向对比 SVG 生成能力。
- 还有 [NovelCatcher](https://github.com/JoJohanse/NovelCatcher)（JS）、[wecom_Bot](https://github.com/JoJohanse/wecom_Bot)（企业微信 + Dify + Flask）。

### 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)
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
| 游戏模组 | VODKA / LARP 兼容加载器 · ASI 宿主 · vicerpf 归档重建 · PowerShell 一键安装器 · Windows Job Object 进程生命周期 |

### 📌 代表项目

| 项目 | 一句话 | 语言 |
| --- | --- | --- |
| [mandy-total-replace](https://github.com/JoJohanse/mandy-total-replace) | GTA VI 全量语音替换：台词与口型不变、只换音色，一键安装 | Python |
| [insideFM-local-zh](https://github.com/JoJohanse/insideFM-local-zh) | GTA VI 实时中英字幕 VODKA ASI 模组，随游戏自动启停 | PowerShell |
| [agent-time-estimate](https://github.com/JoJohanse/agent-time-estimate) | 按「agent 耗时」而非「人日」估算 agent 工作：墙钟 P50/P90/P95 + token 成本 | Python |
| [hermes-kairos](https://github.com/JoJohanse/hermes-kairos) | 主动性对话内核 + hermes-agent 插件：让 agent 先开口 | TypeScript |
| [EmoQunt](https://github.com/JoJohanse/EmoQunt) | 舆情 + 回测 + 因子 + AI 助手的一站式 Web 量化平台 | Python |
| [VisionRouter](https://github.com/JoJohanse/VisionRouter) | 纯文本模型的外挂“眼睛”，跨供应商图文代理 | JavaScript |
| [mimo-vision-router](https://github.com/JoJohanse/mimo-vision-router) | mimo 版图文路由：看图 → 转文字 → 转发 | PowerShell |
| [Wafa](https://github.com/JoJohanse/Wafa) | 带策略引擎和审计链的 Agent 加密钱包 Skill | Python |
| [pelican-bicycle-benchmark](https://github.com/JoJohanse/pelican-bicycle-benchmark) | 同一个骑自行车鹈鹕 prompt 跑 9 家厂商 / 26 个模型，产出全归档 | — |

### 🌱 也在学习 / 摆弄

Fork + 学习向：`vodka`（Windows D3D12 Xbox 兼容层 + 启动器）、`Mandy-love` / `Kerosene-multiplayer`（GTA VI 模组）、`hermes-agent`（会成长的 Agent）、`oh-my-opencode-slim`（多 Agent 编排）、`BettaFish`（多 Agent 舆情助手）、`MiroFish`（群体智能预测）、`LangAlpha`（Claude Code for Finance）、`lawbotics`（AI 合同分析）、`minimind-v`（1 小时从 0 训 26M VLM）、`micro-GPT-For_Learning`、以及早期的 `medicalDB / textemotion / rainfall / FaceLowLight`。

### 📫 Find me

- GitHub：[@JoJohanse](https://github.com/JoJohanse)（30 个公开仓库，其中 18 个自建，Python / TypeScript / JavaScript / PowerShell 为主）
- 时区：Asia/Shanghai，中文 / English 都可交流
- 想聊：Agent 落地、LLM 工具链、多模态代理、量化回测、Agent 安全支付、GTA VI / VODKA 模组——欢迎开 Issue / PR 交流 ✨

<!--
**JoJohanse/JoJohanse** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.
-->
