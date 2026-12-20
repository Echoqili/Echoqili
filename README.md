<div align="center">

# Echo@55

**独立开发者 · 把 AI 的能力落到本机**

MCP Server ｜ 桌面工具 ｜ 自动化流水线

<img src="https://img.shields.io/badge/focus-AI%20Agent%20tooling-8957e5?style=flat-square" />
<img src="https://img.shields.io/badge/platform-Windows%20%2F%20Web-1f6feb?style=flat-square" />
<img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-2ea44f?style=flat-square" />

</div>

我不太写「又一个 demo」。更在意一件事能不能在自己机器上天天跑：AI 要能真的执行命令、桌面工具断网也要能用、重复点 20 次的操作应该收成一条命令。

### 在做的事

- **给 Agent 装上手脚** — 用 MCP 把真实系统的能力接进去，而不只是聊天
- **本地优先的工具** — 数据留在本机，密钥本地加密，不做云端依赖
- **把流程变成命令** — 手工流程 → 可复用脚本 → 可分发 CLI

### 精选项目

#### [ssh-licco](https://github.com/Echoqili/ssh-licco) & [ssh-echo](https://github.com/Echoqili/ssh-echo)

<img src="https://img.shields.io/github/languages/top/Echoqili/ssh-licco?style=flat-square" /> <img src="https://img.shields.io/github/license/Echoqili/ssh-licco?style=flat-square" /> <img src="https://img.shields.io/github/stars/Echoqili/ssh-licco?style=flat-square" />

SSH × AI 两条线协同：**ssh-licco** 是 MCP Server 后端，让 Claude Code / Qoder / Cursor 等 AI 客户端一处配置、直接操作远程主机；**ssh-echo** 是基于 Tauri 2 + React 19 + Rust 的轻量桌面客户端，集成终端、SFTP、数据库、Docker 与 MCP/AI。

#### [skills-manager](https://github.com/Echoqili/skills-manager)

<img src="https://img.shields.io/github/languages/top/Echoqili/skills-manager?style=flat-square" /> <img src="https://img.shields.io/github/license/Echoqili/skills-manager?style=flat-square" />

Skills 的注册表、分发链路和质检闸门，Web + Electron + CLI 三端同源：中文语义检索、安全审计与私有 registry 门禁，外部导入先过规范校验与风险扫描。

#### [shiying · 拾影](https://github.com/Echoqili/shiying)

<img src="https://img.shields.io/github/languages/top/Echoqili/shiying?style=flat-square" /> <img src="https://img.shields.io/github/license/Echoqili/shiying?style=flat-square" />

Windows 桌面应用（PySide6 + yt-dlp）：批量下载视频/MP3，缺字幕时本地 FFmpeg 分段转写，再用 Qoder 或任意 OpenAI 兼容接口生成中文笔记（摘要 / 关键观点 / 时间线 / 行动建议）。密钥走 Windows DPAPI 加密，支持断点续传。

#### [douyin-favorites-organizer](https://github.com/Echoqili/douyin-favorites-organizer)

<img src="https://img.shields.io/github/languages/top/Echoqili/douyin-favorites-organizer?style=flat-square" /> <img src="https://img.shields.io/github/license/Echoqili/douyin-favorites-organizer?style=flat-square" /> <img src="https://img.shields.io/github/stars/Echoqili/douyin-favorites-organizer?style=flat-square" />

抖音收藏夹批量整理：采集 → 语义分类 → 浏览器自动化写回。附带流程文档与可复用 Skill，把一次性脚本沉淀成可重复执行的流程。

#### [antigravity-toolkit](https://github.com/Echoqili/antigravity-toolkit)

<img src="https://img.shields.io/github/languages/top/Echoqili/antigravity-toolkit?style=flat-square" /> <img src="https://img.shields.io/github/license/Echoqili/antigravity-toolkit?style=flat-square" />

Google Antigravity 插件合集 Monorepo，整合 **agy-doctor**（一键跨平台健康诊断）与 **agent-guard**（零依赖安全闸门与每轮 git 检查点）。

### 其他工具

| 项目 | 说明 |
| --- | --- |
| [multi-checkin-dashboard](https://github.com/Echoqili/multi-checkin-dashboard) | 多平台每日自动签到看板（WorkBuddy / Trae / Qoder / MiniMax / CodeArts），零第三方依赖 |
| [openclaw-feishu-deploy](https://github.com/Echoqili/openclaw-feishu-deploy) | 飞书新闻机器人：AI 抓取、分类并推送到飞书，含 Docker / Render 部署链路 |

### 技术栈

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" /> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" /> <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" /> <img src="https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white" /> <img src="https://img.shields.io/badge/PySide6-41CD52?style=flat-square&logo=qt&logoColor=white" /> <img src="https://img.shields.io/badge/MCP-8957E5?style=flat-square" /> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />

<div align="center">
<sub>项目均以 MIT / Apache-2.0 开源，欢迎 Issue 与 PR。</sub>
</div>
