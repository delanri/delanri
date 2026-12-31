# Hi, I'm Delanri

独立开发者 · AI 产品工程师 · 远程工作  
*Indie developer building AI companion & agent products · Remote only.*

我把一个想法从产品定义一路做到上线：角色与交互设计、系统架构、前后端开发、安全加固与部署运维，都是一个人完成。

---

### 🚀 主要作品

- **[Reso (Resonance)](https://reso.love) — 给想被记住的人**  
  面向海外市场的 AI 伴侣产品（BYOK 模式，不到一个月从零上线，二测开放中，邀请码 `HEARTBEAT`）。
  - **透明记忆系统**：角色记住的事对用户完全可见、可改、可删；新事实先作为候选确认，向量查重后合并，并支持每日日记与主题摘要。
  - **手写 MCP Server**：未用官方 SDK，照协议实现无状态 Streamable HTTP + JSON-RPC（`search_memory` / `list_core_memories` / `get_portrait`），可在 Cursor / Claude Code 接入；独立 Bearer Token 仅存 SHA-256 哈希，配套 IP / 单 Token / 每日额度三层限流并拒收批量请求。
  - **多供应商 LLM 网关 & 评测**：统一 OpenAI / Anthropic / Google / DeepSeek 流式、思维链与多模态格式差异，开启 Claude Prompt Caching 降本；自建记忆回归评测（埋 20 个细节答对 19 个），每次调用留档可回放。
  - **安全与商业化**：自查修复 IDOR / SSRF 等 8 处安全问题，API Key 以 AES-256-GCM 加密落库；独立隔离后台（仅本机端口 + TOTP 两步验证）；接入 Patreon OAuth 与 Webhook 订阅同步。

- **本地多 Agent 协作工作台**（2026.12 – 至今，持续迭代中）  
  面向个人开发者的多模型工程编排桌面端（Electron + Vue 3 + Node.js + SQLite，**65 项后端自动化测试全绿**）。
  - **沙盒隔离与协作状态机**：在仓库外创建独立 `git worktree` 隔离改动；确定性状态机管理任务写锁、进程树安全中止与服务重启恢复；采用**主模型实现 + 另一家模型只读独立复核**分工，绑定 `baseCommit` 与 Patch SHA-256 校验安全写回主工作区。
  - **可观测与安全边界**：零模型消耗实时采集本机多 CLI 真实额度；工具调用步骤流式可见并自动脱敏敏感路径；独立本地端口强 CSP 隔离预览服务（禁连工作台 API、防符号链接越界）；一键压缩上下文且完整保留 SQLite 原始记录。
  - **按需检索与 MCP 治理**：自动召回 → 限次按需查原文 / 查动态 → 无命中显式询问的三级检索闭环；双端统一接入隔离态 MCP 并按场景隔离权限，以进程级透明代理打通外部生态。

- **Auren — 长期生产级 AI Agent 全栈系统**（2026.05 – 至今）  
  我自己每天都在用的个人 AI 系统，通过 Codemagic CI/CD 持续交付至 iOS TestFlight，并打通原生 APNs 主动推送（17 模块后端，**69 项自动化测试全绿**）。
  - **19 通道并行上下文管线** + 多模型分级路由；接入 Apple Watch 健康体征（关键词初筛 + 门控模型按需注入）；每轮落盘 Prompt 快照与通道健康度诊断，实测拦截中转站隐性注入与异常。
  - **五层长期记忆与四路混合召回**：SQLite + Qdrant / `bge-m3` 检索 + `bge-reranker-v2-m3` Cross-Encoder 重排，配套 04:15 夜间自动复核、实测分布标定的核心记忆审核与中央任务调度器（互斥锁队列、原子备份与失败熔断）。

- **[Mira — 雨夜咖啡馆](https://github.com/delanri/mira-scene)**（72 小时完成）  
  移动端实时多模态角色互动场景（非聊天列表）。支持语音 / 文字随时打断（`requestId` + `AbortController`）、结构化情绪与动作控制、本地 ComfyUI / 智谱 CogView 异步实时生图、`/debug` 观测页与 **58 个自动化测试**（提供免 API Key 演示模式与 Docker 一键启动）。

- **创意交互与小游戏**  
  - **NO. [   ] ARCADE**（[在线试玩](https://delanri.github.io/pixel-room/) · [源码](https://github.com/delanri/pixel-room)）：约 3 小时完成的像素叙事街机小游戏（Vue 3 + TypeScript + Canvas + Web Audio 零素材库）。把动态难度做成在旁边观战的 NPC，打得吃力时会暗中放水，打太顺了会贴便签捣乱；还做了角色跨出画布摘取系统成就的演出和 4 条结局分支。
  - **回忆杂货铺**（[在线试玩](https://delanri.github.io/birthday-game/) · [设计展示页](https://delanri.github.io/birthday-game/showcase.html) · [源码](https://github.com/delanri/birthday-game)）：一周独立从概念做到上线的像素风叙事翻牌小游戏（Vue 3 + 纯 CSS 零动画库），包含四幕情感弧线、五阶段色彩叙事与二周目卡牌逃跑捣蛋系统。

---

### 🛠 技术栈

- **前端**：Vue 3 · Pinia · TypeScript · Vite · Electron · Canvas / SVG / Three.js · Capacitor 8 (iOS)
- **后端**：Node.js / Express · Python / FastAPI · Flask · REST API · SSE · MCP Server (Streamable HTTP)
- **数据与 AI**：PostgreSQL · SQLite · Qdrant · RAG (Jina v3 / bge-m3 / bge-reranker-v2-m3) · 多模型网关 & Prompt Caching · 多 Agent 编排 · ComfyUI
- **安全与运维**：Linux · Docker Compose · Nginx · Caddy · PM2 · Cloudflare · Codemagic CI/CD · AES-256-GCM · OAuth / Webhook
- **AI 协作**：Claude · Antigravity · Codex（主模型实现 + 跨模型只读交叉审查）

---

📬 **Contact**：`delanri1107@gmail.com`（仅限远程，偏好文字沟通）
