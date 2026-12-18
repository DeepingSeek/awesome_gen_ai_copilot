<a name="readme-top"></a>

<div align="center">

<!-- Banner：将 assets/banner.png 加入仓库后，取消下一行注释即可显示
<img src="assets/banner.png" alt="Awesome Gen AI Copilot banner" width="100%">
-->

<h1>Awesome Gen AI Copilot</h1>

<p><strong>面向个人开发者、超级个体和小型团队的 GenAI / Copilot 项目精选。</strong><br>覆盖 Agent、Skills、Workflow、MCP、Coding Agent、RAG、Azure AI、Foundry 与 GitHub Copilot。</p>

<p>
	<a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
	<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2ea44f?labelColor=555" alt="MIT License"></a>
</p>

<p><em>A curated list of GenAI and Copilot projects for solo developers and small teams.</em></p>

<p><sub>Agents · Skills · Workflows · MCP · Coding agents · RAG · Azure AI · Foundry</sub></p>

</div>

<p align="center"><a href="README.md">English</a> · <b>中文</b></p>

这个列表从多个 Awesome 项目和官方资源中整理而来，并按实际使用场景重新归类。优先收录适合公开发布、方便直接浏览和便于进一步研究的精选入口；完整候选目录作为本地研究资料单独维护。

## Start Here 按目标开始

不确定 Agent、Skill、Workflow 和 MCP 的区别？先看 [分类边界](#classification-分类边界)，再按目标选择入口。

| 我想…… | 从这里开始 |
|---|---|
| 让 AI 独立完成一个任务 | [03. Agents and AI applications](#03-agents-and-ai-applications) |
| 复用现成的 Skills 能力包 | [02. Agent skills and plugins](#02-agent-skills-and-plugins) |
| 把 AI 步骤串成自动化流程 | [04. Workflows and automation](#04-workflows-and-automation) |
| 让 Agent 连接数据、浏览器和工具 | [05. Agent protocols, MCP and tool integration](#05-agent-protocols-mcp-and-tool-integration) |
| 用 AI 辅助写代码和审查 PR | [01. Coding agents and assistants](#01-coding-agents-and-assistants) |
| 自己开发 Agent 应用 | [06. Agent frameworks, runtimes and sandboxes](#06-agent-frameworks-runtimes-and-sandboxes) |
| 做知识库问答或长期记忆 | [07. Knowledge, RAG, data ingestion and research](#07-knowledge-rag-data-ingestion-and-research) |
| 做评测、观测或安全检查 | [08. Agent evaluation, observability and security](#08-agent-evaluation-observability-and-security) |
| 搭建一人公司或虚拟团队 | [10. OPC and virtual teams](#10-opc-and-virtual-teams) |
| 系统学习大模型基础 | [11. Learning, workshops and cookbooks](#11-learning-workshops-and-cookbooks) |
| 在 Azure 或 GitHub Copilot 生态中开发 | [09. Azure AI, Foundry and Copilot](#09-azure-ai-foundry-and-copilot) |
| 找官方 Azure / Foundry 样例 | [09. Azure AI, Foundry and Copilot](#09-azure-ai-foundry-and-copilot) |

## Explore by Category 分类地图

<table align="center" width="100%">
  <tr>
    <td align="center" width="33%" valign="top">
      <big><big>💻</big></big><br>
      <a href="#01-coding-agents-and-assistants"><b>01. Coding agents and assistants</b></a><br>
      <sub>编写、测试和审查代码的 Agent</sub>
    </td>
    <td align="center" width="33%" valign="top">
      <big><big>🧩</big></big><br>
      <a href="#02-agent-skills-and-plugins"><b>02. Agent skills and plugins</b></a><br>
      <sub>可被 Agent 调用的复用能力包</sub>
    </td>
    <td align="center" width="33%" valign="top">
      <big><big>🤖</big></big><br>
      <a href="#03-agents-and-ai-applications"><b>03. Agents and AI applications</b></a><br>
      <sub>可独立接收目标并执行任务的 Agent 与应用</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%" valign="top">
      <big><big>🔁</big></big><br>
      <a href="#04-workflows-and-automation"><b>04. Workflows and automation</b></a><br>
      <sub>由触发器、步骤和审批组成的流程</sub>
    </td>
    <td align="center" width="33%" valign="top">
      <big><big>🔌</big></big><br>
      <a href="#05-agent-protocols-mcp-and-tool-integration"><b>05. Agent protocols, MCP and tool integration</b></a><br>
      <sub>以结构化方式访问数据、工具和外部系统</sub>
    </td>
    <td align="center" width="33%" valign="top">
      <big><big>🏗️</big></big><br>
      <a href="#06-agent-frameworks-runtimes-and-sandboxes"><b>06. Agent frameworks, runtimes and sandboxes</b></a><br>
      <sub>构建 Agent 的 SDK、框架与运行时</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%" valign="top">
      <big><big>📚</big></big><br>
      <a href="#07-knowledge-rag-data-ingestion-and-research"><b>07. Knowledge, RAG, data ingestion and research</b></a><br>
      <sub>知识检索、记忆与研究工作流</sub>
    </td>
    <td align="center" width="33%" valign="top">
      <big><big>🧪</big></big><br>
      <a href="#08-agent-evaluation-observability-and-security"><b>08. Agent evaluation, observability and security</b></a><br>
      <sub>评测、观测与安全检查</sub>
    </td>
    <td align="center" width="33%" valign="top">
      <big><big>☁️</big></big><br>
      <a href="#09-azure-ai-foundry-and-copilot"><b>09. Azure AI, Foundry and Copilot</b></a><br>
      <sub>微软云与 GitHub Copilot 生态</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%" valign="top">
      <big><big>👥</big></big><br>
      <a href="#10-opc-and-virtual-teams"><b>10. OPC and virtual teams</b></a><br>
      <sub>一人公司、角色分工与虚拟团队</sub>
    </td>
    <td align="center" width="33%" valign="top">
      <big><big>🎓</big></big><br>
      <a href="#11-learning-workshops-and-cookbooks"><b>11. Learning, workshops and cookbooks</b></a><br>
      <sub>课程、教程与基础参考资料</sub>
    </td>
    <td align="center" width="33%" valign="top">
      <big><big>⭐</big></big><br>
      <a href="#12-awesome-collections"><b>12. Awesome collections</b></a><br>
      <sub>用于发现资源的导航型合集</sub>
    </td>
  </tr>
</table>

## Classification 分类边界

同一个项目可能同时具备多种能力，分类时以它最主要的使用方式和项目定位为准。这是编辑规则建议，不代表项目官方定义。

| 概念 | 核心解释 |
|---|---|
| Agent | 可独立接收目标、规划并执行任务的软件。 |
| Skill | 被 Agent 调用的可复用能力包，封装任务步骤、工具边界、输入输出和领域知识。 |
| Workflow | 由触发器、步骤、工具、状态和人工审批串联任务的流程。 |
| Framework | 用于构建 Agent、管理状态和编排工具调用的 SDK 或运行时。 |

MCP 单独说明：它是让 Agent 以结构化方式访问数据、工具和外部系统的协议与生态，不与上表四类同层比较。

## 近 7 日⭐Star 增长 Top 15

按最近 7 天 GitHub Stars 净增量排序，仅统计已收录项目。

<!-- BEGIN:recent-updates -->
_2026-12-11 → 2026-12-18_

1. [mattpocock/skills](https://github.com/mattpocock/skills) <sub>+6.3k ★ · ★ 351.2k</sub>
2. [tt-a1i/archify](https://github.com/tt-a1i/archify) <sub>+4.2k ★ · ★ 112.0k</sub>
3. [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight) <sub>+4.1k ★ · ★ 74.6k</sub>
4. [obra/superpowers](https://github.com/obra/superpowers) <sub>+3.6k ★ · ★ 340.0k</sub>
5. [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) <sub>+3.4k ★ · ★ 296.9k</sub>
6. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) <sub>+3.4k ★ · ★ 274.0k</sub>
7. [affaan-m/ECC](https://github.com/affaan-m/ECC) <sub>+3.2k ★ · ★ 324.4k</sub>
8. [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) <sub>+2.6k ★ · ★ 165.1k</sub>
9. [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) <sub>+2.5k ★ · ★ 176.7k</sub>
10. [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) <sub>+2.3k ★ · ★ 130.5k</sub>
11. [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) <sub>+2.2k ★ · ★ 121.8k</sub>
12. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) <sub>+2.1k ★ · ★ 221.5k</sub>
13. [anthropics/skills](https://github.com/anthropics/skills) <sub>+2.1k ★ · ★ 209.2k</sub>
14. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) <sub>+2.0k ★ · ★ 85.5k</sub>
15. [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) <sub>+1.8k ★ · ★ 241.8k</sub>
<!-- END:recent-updates -->

## Contents 目录

1. [01. Coding agents and assistants](#01-coding-agents-and-assistants)
2. [02. Agent skills and plugins](#02-agent-skills-and-plugins)
3. [03. Agents and AI applications](#03-agents-and-ai-applications)
4. [04. Workflows and automation](#04-workflows-and-automation)
5. [05. Agent protocols, MCP and tool integration](#05-agent-protocols-mcp-and-tool-integration)
6. [06. Agent frameworks, runtimes and sandboxes](#06-agent-frameworks-runtimes-and-sandboxes)
7. [07. Knowledge, RAG, data ingestion and research](#07-knowledge-rag-data-ingestion-and-research)
8. [08. Agent evaluation, observability and security](#08-agent-evaluation-observability-and-security)
9. [09. Azure AI, Foundry and Copilot](#09-azure-ai-foundry-and-copilot)
10. [10. OPC and virtual teams](#10-opc-and-virtual-teams)
11. [11. Learning, workshops and cookbooks](#11-learning-workshops-and-cookbooks)
12. [12. Awesome collections](#12-awesome-collections)
13. [Watchlist](#watchlist)
14. [License and attribution](#license-and-attribution)

## 01. Coding agents and assistants

面向需求澄清、代码编写、测试、审查和软件交付的可执行 Agent；通用工作流套件单独放在 Workflow 分类。

### Coding agent products

- [Claude Code](https://github.com/anthropics/claude-code) - 面向代码仓库的终端 Coding Agent，支持工具调用和开发工作流。 <sub>更新 2026-12-17 · ★ 159.5k</sub>
- [Codex](https://github.com/openai/codex) - 支持沙箱执行的开源终端 Coding Agent。 <sub>更新 2026-12-18 · ★ 139.0k · Apache-2.0</sub>
- [OpenCode](https://github.com/anomalyco/opencode) - 开源、模型无关的终端 Coding Agent。 <sub>更新 2026-12-18 · ★ 234.0k · MIT</sub>
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) - Google Gemini 的开源终端 Agent，支持终端和 MCP 工作流。 <sub>更新 2026-12-18 · ★ 110.0k · Apache-2.0</sub>
- [OpenHands](https://github.com/OpenHands/OpenHands) - 支持终端、浏览器和沙箱执行的软件开发 Agent 平台。 <sub>更新 2026-12-18 · ★ 95.8k · MIT</sub>
- [Cline](https://github.com/cline/cline) - 可在 VS Code 中执行工具调用和代码任务的模型无关 Agent。 <sub>更新 2026-12-16 · ★ 72.2k · Apache-2.0</sub>
- [Qwen Code](https://github.com/QwenLM/qwen-code) - 面向终端代码开发和任务执行的开源 Agent。 <sub>更新 2026-12-18 · ★ 31.5k · Apache-2.0</sub>
- [Pi](https://github.com/earendil-works/pi) - 面向终端任务执行的 Coding Agent 和可扩展运行时。 <sub>更新 2026-12-18 · ★ 127.6k · MIT</sub>
- [Goose](https://github.com/aaif-goose/goose) - 可扩展的代码和任务执行 Agent，支持工具与模型集成。 <sub>更新 2026-12-17 · ★ 57.8k · Apache-2.0</sub>
- [GitHub Copilot CLI](https://github.com/github/copilot-cli) - GitHub 官方终端入口，把 Copilot 编码 Agent 带到命令行。 <sub>更新 2026-12-18 · ★ 11.6k · NOASSERTION</sub>
- [oh-my-pi](https://github.com/can1357/oh-my-pi) - 内置 IDE 能力的 Coding Agent，直接在代码仓库中工作。 <sub>更新 2026-12-18 · ★ 41.3k · MIT</sub>
- [Continue](https://github.com/continuedev/continue) - 可连接不同模型的开源代码助手和 Agent 平台。 <sub>更新 2026-12-09 · ★ 36.7k · Apache-2.0</sub>

### Coding agent management

- [Orca](https://github.com/stablyai/orca) - 运行和管理多个并行 Coding Agent，支持桌面、移动端和远程运行时。 <sub>更新 2026-12-18 · ★ 192.7k · MIT</sub>
- [t3code](https://github.com/pingdotgg/t3code) - 在任意电脑或手机上控制 Claude Code、Codex 等 Coding Agent。 <sub>更新 2026-12-18 · ★ 104.2k · MIT</sub>
- [CC Switch](https://github.com/farion1231/cc-switch) - 管理 Coding Agent 配置与模型切换的桌面工具。 <sub>更新 2026-12-18 · ★ 162.2k · MIT</sub>
- [Claude Code Router](https://github.com/musistudio/claude-code-router) - 为 Claude Code 提供模型路由和工具编排能力。 <sub>更新 2026-11-21 · ★ 38.6k · MIT</sub>

### Coding agent research and benchmarks

- [SWE-agent](https://github.com/SWE-agent/SWE-agent) - 针对真实 GitHub Issue 的软件工程 Agent。 <sub>更新 2026-12-14 · ★ 21.0k · MIT</sub>

### Review and repository automation

- [PR-Agent](https://github.com/The-PR-Agent/pr-agent) - 自动分析 Pull Request 并生成审查、说明和改进建议。 <sub>更新 2026-12-16 · ★ 17.1k · MIT</sub>

### Agent conventions

- [AGENTS.md](https://github.com/agentsmd/agents.md) - 在代码仓库中声明 Agent 约束、命令和工作流的通用格式。 <sub>更新 2026-09-10 · ★ 26.1k · MIT</sub>

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

## 02. Agent skills and plugins

将任务步骤、工具边界、输入输出和领域知识封装为可被 Agent 调用的能力包；它们不是独立负责目标规划和执行的 Agent。

### Skills catalogs

- [Anthropic Skills](https://github.com/anthropics/skills) - Claude Skills 的官方参考集合，包含文档、表格、演示文稿等技能。 <sub>更新 2026-12-17 · ★ 209.2k</sub>
- [Awesome Claude Skills](https://github.com/ComposioHQ/awesome-claude-skills) - Claude Skills 和相关资源的精选目录。 <sub>更新 2026-09-18 · ★ 81.8k</sub>
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills) - 跨 Agent 客户端的 Skills 发现与参考入口。 <sub>更新 2026-12-15 · ★ 38.2k · MIT</sub>
- [Awesome Skills](https://github.com/vivy-yi/awesome-skills) - 跨领域 Agent Skills 聚合列表。 <sub>更新 2026-06-07 · ★ <1k · MIT</sub>
- [Awesome OpenClaw Skills](https://github.com/VoltAgent/awesome-openclaw-skills) - OpenClaw Skills 的精选目录。 <sub>更新 2026-12-13 · ★ 54.3k · MIT</sub>

### Official plugins and extensions

- [Claude Code Official Plugins](https://github.com/anthropics/claude-plugins-official) - Claude Code 官方插件目录，包含可复用的 Agent 能力。 <sub>更新 2026-12-18 · ★ 50.1k · Apache-2.0</sub>
- [Cursor Plugins](https://github.com/cursor/plugins) - Cursor 插件规范与官方插件集合。 <sub>更新 2026-12-18 · ★ 26.1k</sub>

### Skills packages and domain capabilities

- [Superpowers](https://github.com/obra/superpowers) - 面向软件开发 Agent 的技能框架和工程工作流。 <sub>更新 2026-12-18 · ★ 340.0k · MIT</sub>
- [Agent Skills](https://github.com/addyosmani/agent-skills) - 面向编码 Agent 的工程技能和命令工作流。 <sub>更新 2026-12-03 · ★ 125.5k · MIT</sub>
- [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) - Vercel 生态相关的 Agent Skills 集合。 <sub>更新 2026-12-11 · ★ 36.1k</sub>
- [NVIDIA Skills](https://github.com/NVIDIA/skills) - 面向 Physical AI、CUDA、仿真和 RAG 等场景的技能集合。 <sub>更新 2026-12-18 · ★ 4.5k · Apache-2.0</sub>
- [.NET Agent Skills](https://github.com/dotnet/skills) - .NET、AI、RAG、Agent 和 MCP 开发技能。 <sub>更新 2026-12-18 · ★ 6.6k · MIT</sub>
- [Trail of Bits Skills](https://github.com/trailofbits/skills) - 安全研究、漏洞发现、审计和验证技能。 <sub>更新 2026-12-17 · ★ 9.0k · CC-BY-SA-4.0</sub>
- [Context Engineering Skills](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) - 面向上下文工程和 Agent 任务设计的技能集合。 <sub>更新 2026-11-27 · ★ 18.5k · MIT</sub>
- [Agent Skills for Marketing](https://github.com/aaron-he-zhu/aaron-marketing-skills) - 覆盖 SEO、GEO、广告、邮件和增长运营的营销技能。 <sub>更新 2026-12-18 · ★ 3.3k · Apache-2.0</sub>
- [Matt Pocock Skills](https://github.com/mattpocock/skills) - 面向 Claude Code 的 Skills 集合与工程实践。 <sub>更新 2026-12-17 · ★ 351.2k · MIT</sub>
- [Andrej Karpathy Skills](https://github.com/multica-ai/andrej-karpathy-skills) - 将工程方法整理为 Coding Agent Skills 的实践集合。 <sub>更新 2026-04-20 · ★ 241.8k</sub>
- [UI UX Pro Max Skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) - 面向 Agent 界面设计、前端实现和 UX 评审的技能包。 <sub>更新 2026-12-17 · ★ 165.1k · MIT</sub>
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) - 用于约束 Agent 设计判断和输出质量的 Skill。 <sub>更新 2026-12-17 · ★ 130.5k · MIT</sub>
- [Last 30 Days Skill](https://github.com/mvanhorn/last30days-skill) - 跨网站检索、研究和总结的 Agent Skill。 <sub>更新 2026-12-18 · ★ 85.5k · MIT</sub>
- [Marketing Skills](https://github.com/coreyhaines31/marketingskills) - 覆盖营销、SEO、增长和转化流程的 Skills 集合。 <sub>更新 2026-12-17 · ★ 66.9k · MIT</sub>
- [Obsidian Skills](https://github.com/kepano/obsidian-skills) - 面向 Obsidian 知识管理与自动化的 Agent Skills。 <sub>更新 2026-12-14 · ★ 59.2k · MIT</sub>
- [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) - 面向科研检索、分析和写作的 Agent Skills。 <sub>更新 2026-12-14 · ★ 60.9k · MIT</sub>
- [Diagram Design](https://github.com/cathrynlavery/diagram-design) - 用于生成架构图和流程图的 Agent Skill。 <sub>更新 2026-12-16 · ★ 82.8k · MIT</sub>
- [Wshobson Agents](https://github.com/wshobson/agents) - 跨多个 Coding Agent harness 的插件、Skills 和工作流集合。 <sub>更新 2026-12-14 · ★ 43.9k · MIT</sub>
- [ai-skills](https://github.com/sanjay3290/ai-skills) - 面向 Claude Code、Cursor、Codex 和 Gemini CLI 的 24 个跨平台 Agent Skills，覆盖数据库、消息、研究、语音合成、DevOps 和 Google Workspace。 <sub>更新 2026-11-02 · ★ <1k · Apache-2.0</sub>
- [Archify](https://github.com/tt-a1i/archify) - 将想法、计划或代码库转换为可交互图表的 Agent Skill，支持 Claude Code、Codex 等客户端。 <sub>更新 2026-12-18 · ★ 112.0k · Apache-2.0</sub>
- [baoyu-skills](https://github.com/JimLiu/baoyu-skills) - 作者 Baoyu 分享的 20 多个 Agent Skills，覆盖封面图、文章配图和公众号发布等内容创作流程。 <sub>更新 2026-11-20 · ★ 28.5k · MIT</sub>
- [md2wechat-skill](https://github.com/geekjourneyx/md2wechat-skill) - 面向 AI Agent 的微信公众号 CLI 与 Skill，支持 Markdown 排版、AI 配图、预览和草稿创建。 <sub>更新 2026-12-04 · ★ 3.8k · NOASSERTION</sub>
- [guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill) - 为 Claude Code 和 Codex 生成小红书图文轮播与公众号封面的 Skill，提供 28 种版式和 10 种主题。 <sub>更新 2026-10-30 · ★ 8.6k · AGPL-3.0</sub>
- [Stitch Skills](https://github.com/google-labs-code/stitch-skills) - 面向 Stitch MCP Server 的 Agent Skills 集合，遵循开放的 Agent Skills 标准，适合 UI 和前端开发。 <sub>更新 2026-12-16 · ★ 18.4k · Apache-2.0</sub>

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

## 03. Agents and AI applications

可独立接收目标、规划并执行任务的 Agent 产品，以及便于发现应用形态的项目合集。

### Agents

- [OpenClaw](https://github.com/openclaw/openclaw) - 自托管个人助理、频道、Skills、记忆和工具编排运行时。 <sub>更新 2026-12-18 · ★ 396.4k · MIT</sub>
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) - 支持记忆、工具、浏览器和长期任务的个人 Agent。 <sub>更新 2026-12-18 · ★ 274.0k · NOASSERTION</sub>
- [LibreChat](https://github.com/LibreChat-AI/LibreChat) - 支持多模型、Agent、MCP 和自托管部署的对话应用。 <sub>更新 2026-12-18 · ★ 48.3k · MIT</sub>
- [nanobot](https://github.com/HKUDS/nanobot) - 轻量、可本地运行的个人 AI Agent。 <sub>更新 2026-12-18 · ★ 50.8k · MIT</sub>
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw) - 可自托管的个人 AI 助手项目。 <sub>更新 2026-12-18 · ★ 38.5k · Apache-2.0</sub>
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) - 本地优先的文档、RAG、Agent 和工作区应用。 <sub>更新 2026-12-17 · ★ 69.4k · MIT</sub>
- [Agent Zero](https://github.com/agent0ai/agent-zero) - 支持工具、子 Agent 和本地运行的可扩展个人 AI Agent。 <sub>更新 2026-12-18 · ★ 20.2k · NOASSERTION</sub>
- [Open Interpreter](https://github.com/openinterpreter/openinterpreter) - 通过自然语言执行代码、调用工具和完成计算机任务的 Agent。 <sub>更新 2026-12-14 · ★ 69.1k · Apache-2.0</sub>
- [openfilm](https://github.com/openfilm/openfilm) - 开源 AI 视频 Agent，可将 Coding Agent 转变为视频制作 Agent，并提供编辑器调整生成内容。 <sub>更新 2026-12-18 · ★ 10.9k · MIT</sub>
- [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) - 探索自主任务分解、工具使用和 Agent 运行的开源项目。 <sub>更新 2026-12-18 · ★ 188.6k · NOASSERTION</sub>
- [Khoj](https://github.com/khoj-ai/khoj) - 结合个人知识库、研究和自动化能力的 AI Agent。 <sub>更新 2026-12-18 · ★ 38.5k · AGPL-3.0</sub>

### Browser agents and web automation

- [Browser Use](https://github.com/browser-use/browser-use) - 让 Agent 通过浏览器完成网页操作和任务执行。 <sub>更新 2026-12-16 · ★ 123.8k · MIT</sub>
- [Skyvern](https://github.com/Skyvern-AI/skyvern) - 基于视觉和 LLM 的浏览器自动化平台。 <sub>更新 2026-12-18 · ★ 23.7k · AGPL-3.0</sub>
- [agent-browser](https://github.com/vercel-labs/agent-browser) - 提供 CLI 和浏览器控制能力的 Agent 自动化工具。 <sub>更新 2026-12-18 · ★ 56.5k · Apache-2.0</sub>

### Agent project collections

- [Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps) - 可运行的 AI Agent、Agent Skills、RAG 和 LLM 应用集合。 <sub>更新 2026-12-18 · ★ 148.4k · Apache-2.0</sub>
- [Awesome AI Agents](https://github.com/e2b-dev/awesome-ai-agents) - AI Agent 项目、框架和应用发现入口。 <sub>更新 2026-12-05 · ★ 31.4k · NOASSERTION</sub>

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

## 04. Workflows and automation

由触发器、步骤、工具、状态和人工审批串联任务的流程与自动化项目，重点是如何组织一次完整执行，而不是提供单个能力。

### Workflow automation

- [n8n](https://github.com/n8n-io/n8n) - 可视化工作流自动化平台，支持 AI Agent 节点和外部系统连接。 <sub>更新 2026-12-18 · ★ 214.5k · NOASSERTION</sub>
- [Dify](https://github.com/langgenius/dify) - 可视化构建 Agent、LLM 应用和工作流的开发平台。 <sub>更新 2026-12-18 · ★ 163.3k · NOASSERTION</sub>
- [Langflow](https://github.com/langflow-ai/langflow) - 可视化编排 LLM、Agent 和 RAG 应用的工作流平台。 <sub>更新 2026-12-18 · ★ 157.4k · MIT</sub>

### Agent workflow suites

- [DeerFlow](https://github.com/bytedance/deer-flow) - 面向研究、写作和知识处理的 Agent 工作流项目。 <sub>更新 2026-12-18 · ★ 86.6k · MIT</sub>
- [gstack](https://github.com/garrytan/gstack) - 面向软件开发流程的 Claude Code 角色与工作流集合。 <sub>更新 2026-12-18 · ★ 144.7k · MIT</sub>
- [Everything Claude Code](https://github.com/affaan-m/ECC) - Claude Code 的 Agent、Hooks 和开发工作流集合。 <sub>更新 2026-12-17 · ★ 324.4k · MIT</sub>
- [Ruflo](https://github.com/ruvnet/ruflo) - 面向 Agent 编排、记忆管理和自治工作流的运行时。 <sub>更新 2026-12-18 · ★ 84.6k · MIT</sub>
- [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) - 面向 AI 辅助软件开发的角色、阶段和交付工作流方法。 <sub>更新 2026-12-18 · ★ 57.0k · NOASSERTION</sub>
- [Oh My ClaudeCode](https://github.com/Yeachan-Heo/oh-my-claudecode) - Claude Code 的多 Agent 协作和任务编排扩展。 <sub>更新 2026-12-18 · ★ 41.4k · MIT</sub>
- [ccblog](https://github.com/Mor-Li/ccblog) - 面向微信公众号文章生成的多 Agent 自动化流水线。 <sub>更新 2026-07-20 · ★ <1k · MIT</sub>

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

## 05. Agent protocols, MCP and tool integration

让 Agent 以结构化方式访问数据、工具、浏览器和外部系统。

### Protocols and interaction standards

- [Model Context Protocol](https://github.com/modelcontextprotocol/modelcontextprotocol) - MCP 协议、规范和生态入口。 <sub>更新 2026-12-18 · ★ 10.0k · NOASSERTION</sub>
- [Agent2Agent (A2A)](https://github.com/a2aproject/A2A) - 用于 Agent 应用之间通信与互操作的开放协议，与 MCP 解决的问题不同。 <sub>更新 2026-12-16 · ★ 27.0k · Apache-2.0</sub>
- [Agent Client Protocol](https://github.com/agentclientprotocol/agent-client-protocol) - 连接代码编辑器和 Agent 运行时的协议。 <sub>更新 2026-12-16 · ★ 4.9k · Apache-2.0</sub>
- [AG-UI](https://github.com/ag-ui-protocol/ag-ui) - 将 Agent 状态、事件和人机交互流式传输到前端应用。 <sub>更新 2026-12-18 · ★ 23.0k · MIT</sub>

### Servers, clients and connectors

- [MCP Registry](https://github.com/modelcontextprotocol/registry) - MCP 官方 Server 注册表，适合作为权威的 MCP Server 发现入口。 <sub>更新 2026-12-18 · ★ 7.6k · NOASSERTION</sub>
- [MCP Servers](https://github.com/modelcontextprotocol/servers) - 官方 MCP Server 参考实现和示例。 <sub>更新 2026-12-18 · ★ 93.0k · NOASSERTION</sub>
- [GitHub MCP Server](https://github.com/github/github-mcp-server) - 让 Agent 通过 MCP 使用 GitHub 数据和操作。 <sub>更新 2026-12-18 · ★ 35.4k · MIT</sub>
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - 基于 Playwright 的浏览器操作 MCP Server。 <sub>更新 2026-12-17 · ★ 41.2k · Apache-2.0</sub>
- [AWS MCP](https://github.com/awslabs/mcp) - AWS 服务、知识和工具的 MCP 集合。 <sub>更新 2026-12-17 · ★ 10.0k · Apache-2.0</sub>
- [Context7](https://github.com/upstash/context7) - 通过 MCP 为 Agent 提供最新的库和框架文档上下文。 <sub>更新 2026-12-17 · ★ 66.6k · MIT</sub>
- [Agent-Reach](https://github.com/Panniantong/Agent-Reach) - 为 Agent 提供互联网信息访问能力的工具集。 <sub>更新 2026-12-12 · ★ 121.8k · MIT</sub>
- [Concat](https://github.com/jub0t/Concat) - 本地优先、开源的跨平台视频编辑器（测试版），可通过 JSON-RPC API 和 MCP 进行脚本化控制。 <sub>更新 2026-12-18 · ★ 28.2k · AGPL-3.0</sub>
- [CLI-Anything](https://github.com/HKUDS/CLI-Anything) - 把传统软件的操作能力封装为 Agent 可调用的 CLI，使软件变得 Agent 原生。 <sub>更新 2026-11-20 · ★ 74.5k · Apache-2.0</sub>

### Collections and courses

- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - MCP Server 发现目录。 <sub>更新 2026-12-16 · ★ 99.3k · MIT</sub>

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

## 06. Agent frameworks, runtimes and sandboxes

用于构建 Agent、管理状态、编排多 Agent 和运行工具调用工作流的 SDK、框架与基础设施。

### Agent frameworks and SDKs

- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - 支持工具、handoffs、guardrails 和 tracing 的 Python Agent SDK。 <sub>更新 2026-12-18 · ★ 31.3k · MIT</sub>
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - 面向类型安全、结构化输出和可测试 Agent 的 Python 框架。 <sub>更新 2026-12-18 · ★ 21.8k · MIT</sub>
- [LangGraph](https://github.com/langchain-ai/langgraph) - 面向有状态、可分支和可恢复 Agent 工作流的图编排框架。 <sub>更新 2026-12-18 · ★ 46.5k · MIT</sub>
- [Google ADK](https://github.com/google/adk-python) - 面向代码优先 Agent、评估和部署的 Google 开发框架。 <sub>更新 2026-12-18 · ★ 22.7k · Apache-2.0</sub>
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) - 微软的 Agent 构建、编排与部署框架，支持 Python 和 .NET，以及多 Agent 工作流。 <sub>更新 2026-12-18 · ★ <1k · MIT</sub>
- [CrewAI](https://github.com/crewAIInc/crewAI) - 通过角色和任务组织多 Agent 协作。 <sub>更新 2026-12-18 · ★ 62.0k · MIT</sub>
- [LangChain](https://github.com/langchain-ai/langchain) - 提供模型、工具、检索和 Agent 组合能力的开发框架。 <sub>更新 2026-12-18 · ★ 150.9k · MIT</sub>
- [smolagents](https://github.com/huggingface/smolagents) - Hugging Face 的轻量代码型 Agent 框架。 <sub>更新 2026-12-17 · ★ 30.9k · Apache-2.0</sub>
- [Agno](https://github.com/agno-agi/agno) - 支持模型、工具、知识和记忆的轻量 Agent 框架。 <sub>更新 2026-12-18 · ★ 43.5k · Apache-2.0</sub>
- [Mastra](https://github.com/mastra-ai/mastra) - 面向 TypeScript Agent、工作流、记忆和可观测性的框架。 <sub>更新 2026-12-18 · ★ 30.3k · NOASSERTION</sub>
- [DSPy](https://github.com/stanfordnlp/dspy) - 以程序化方式优化提示词和语言模型调用。 <sub>更新 2026-12-18 · ★ 39.6k · MIT</sub>
- [Stagehand](https://github.com/browserbase/stagehand) - 结合自然语言和 Playwright 构建浏览器 Agent 的框架。 <sub>更新 2026-12-18 · ★ 26.4k · MIT</sub>
- [mcp-use](https://github.com/mcp-use/mcp-use) - 使用 MCP 构建 Agent 和客户端应用的开发库。 <sub>更新 2026-12-17 · ★ 11.1k · MIT</sub>
- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) - Anthropic 官方 Python SDK，复用 Claude Code 的 Agent 循环、工具和会话能力来构建 Agent。 <sub>更新 2026-12-17 · ★ 8.8k · MIT</sub>
- [Strands Agents](https://github.com/strands-agents/harness-sdk) - 开源 SDK，用于构建可投入生产的 Agent Harness，支持 Python 与 TypeScript，模型和云平台不限。 <sub>更新 2026-12-18 · ★ 9.5k · Apache-2.0</sub>
- [AI SDK](https://github.com/vercel/ai) - Vercel 推出的 TypeScript AI 工具包，用于构建 AI 应用和 Agent。 <sub>更新 2026-12-18 · ★ 28.6k · NOASSERTION</sub>
- [AgentScope](https://github.com/agentscope-ai/agentscope) - 用于构建和运行可观察、可理解、可信赖 Agent 的框架。 <sub>更新 2026-12-18 · ★ 37.7k · Apache-2.0</sub>

### Multi-agent platforms

- [CAMEL](https://github.com/camel-ai/camel) - 面向多 Agent 协作、模拟和研究的框架。 <sub>更新 2026-12-16 · ★ 18.1k · Apache-2.0</sub>
- [MiroFish](https://github.com/666ghj/MiroFish) - 用于群体智能、预测和多 Agent 模拟的开源平台。 <sub>更新 2026-10-16 · ★ 88.4k · AGPL-3.0</sub>

### Agent infrastructure, UI and observability

- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) - 支持插件化扩展和工具调用的 Agent harness。 <sub>更新 2026-12-17 · ★ 296.9k · MIT</sub>
- [E2B](https://github.com/e2b-dev/e2b) - 为 Agent 生成代码和执行任务提供隔离的云端环境。 <sub>更新 2026-12-17 · ★ 15.3k · Apache-2.0</sub>
- [CopilotKit](https://github.com/CopilotKit/CopilotKit) - Agent-native 应用、生成式 UI、共享状态和人工审批流程。 <sub>更新 2026-12-17 · ★ 39.3k · MIT</sub>
- [Headroom](https://github.com/headroomlabs-ai/headroom) - 压缩上下文和工具输出，降低 Agent 长上下文开销。 <sub>更新 2026-12-18 · ★ 82.2k · Apache-2.0</sub>
- [LiteLLM](https://github.com/BerriAI/litellm) - 统一多模型调用、路由、回退和成本治理的网关。 <sub>更新 2026-12-18 · ★ 65.3k · NOASSERTION</sub>

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

## 07. Knowledge, RAG, data ingestion and research

知识检索、记忆和研究相关的项目；个人业务与虚拟团队项目见 OPC 分类。

### RAG and data layer

- [LlamaIndex](https://github.com/run-llama/llama_index) - 数据连接、索引、检索和 Agent 应用框架。 <sub>更新 2026-12-17 · ★ 53.3k · MIT</sub>
- [Haystack](https://github.com/deepset-ai/haystack) - 用于搜索、RAG 和 Agent Pipeline 的模块化框架。 <sub>更新 2026-12-17 · ★ 27.3k · Apache-2.0</sub>
- [Chroma](https://github.com/chroma-core/chroma) - 面向 AI 应用的开源向量数据库。 <sub>更新 2026-12-11 · ★ 29.9k · Apache-2.0</sub>
- [Qdrant](https://github.com/qdrant/qdrant) - 支持过滤和相似度检索的向量数据库。 <sub>更新 2026-12-18 · ★ 36.1k · Apache-2.0</sub>
- [pgvector](https://github.com/pgvector/pgvector) - 在 PostgreSQL 中实现向量相似度搜索。 <sub>更新 2026-12-18 · ★ 24.1k · NOASSERTION</sub>
- [GraphRAG](https://github.com/microsoft/graphrag) - 将图结构和社区摘要结合到检索增强生成中的系统。 <sub>更新 2026-12-14 · ★ 37.1k · MIT</sub>
- [Azure Search OpenAI Demo](https://github.com/Azure-Samples/azure-search-openai-demo) - Azure AI Search 与 Azure OpenAI 的企业 RAG 代表样例，持续维护。 <sub>更新 2026-12-03 · ★ 7.8k · MIT</sub>
- [Firecrawl](https://github.com/firecrawl/firecrawl) - 将网页转换为适合 LLM 和 Agent 使用的结构化内容的数据平台。 <sub>更新 2026-12-17 · ★ 221.5k · AGPL-3.0</sub>
- [Crawl4AI](https://github.com/unclecode/crawl4ai) - 面向 LLM 和 Agent 的开源网页抓取与爬取框架。 <sub>更新 2026-12-16 · ★ 89.1k · Apache-2.0</sub>

### Agent memory

- [Mem0](https://github.com/mem0ai/mem0) - 跨会话记忆、时间检索和 Agent 上下文管理。 <sub>更新 2026-12-16 · ★ 70.7k · Apache-2.0</sub>
- [Letta](https://github.com/letta-ai/letta) - 支持有状态 Agent 和可编辑长期记忆的平台。 <sub>更新 2026-10-18 · ★ 25.8k · Apache-2.0</sub>
- [Cognee](https://github.com/topoteretes/cognee) - 将知识图谱、记忆和检索组合起来的 Agent 数据层。 <sub>更新 2026-12-17 · ★ 34.1k · Apache-2.0</sub>
- [OpenViking](https://github.com/volcengine/OpenViking) - 面向 Agent 记忆、知识和 Skills 的上下文数据库。 <sub>更新 2026-12-18 · ★ 43.8k · AGPL-3.0</sub>
- [Hindsight](https://github.com/vectorize-io/hindsight) - 面向长期记忆和个性化检索的 Agent 记忆系统。 <sub>更新 2026-12-17 · ★ 74.6k · MIT</sub>
- [Claude Code Memory](https://github.com/thedotmack/claude-mem) - 为 Coding Agent 保存和检索跨会话工作上下文。 <sub>更新 2026-12-18 · ★ 123.3k · Apache-2.0</sub>

### Codebase intelligence

- [Graphify](https://github.com/Graphify-Labs/graphify) - 把代码库、文档、SQL schema、配置和 PDF 转为可查询的知识图谱，基于本地 AST 解析。 <sub>更新 2026-12-17 · ★ 162.2k · Apache-2.0</sub>
- [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) - 本地代码智能工具，将代码、文档和基础设施组织为持久图谱，并通过 MCP 提供访问。 <sub>更新 2026-12-18 · ★ 50.1k · MIT</sub>
- [CodeGraph](https://github.com/colbymchenry/codegraph) - 将代码库建模为知识图谱，帮助 Coding Agent 理解和导航代码。 <sub>更新 2026-12-13 · ★ 80.4k · MIT</sub>
- [Understand Anything](https://github.com/Egonex-AI/Understand-Anything) - 用于代码库理解、可视化和知识图谱构建的 Agent 工具。 <sub>更新 2026-12-17 · ★ 96.9k · MIT</sub>

### Research and knowledge workflows

- [AutoResearch](https://github.com/karpathy/autoresearch) - 让 Agent 自动修改实验代码并迭代运行研究实验的工作流。 <sub>更新 2026-03-26 · ★ 102.5k</sub>
- [GPT Researcher](https://github.com/assafelovic/gpt-researcher) - 可接入多种 LLM 的自主深度研究 Agent，能够围绕任意数据进行调研并生成报告。 <sub>更新 2026-12-16 · ★ 31.2k · Apache-2.0</sub>

### RAG collections

- [Awesome RAG](https://github.com/brandonhimpfen/awesome-rag) - RAG 框架、向量数据库和检索工具发现入口。 <sub>更新 2026-12-07 · ★ <1k</sub>

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

## 08. Agent evaluation, observability and security

评测、可观测性、红队与安全检查相关的项目，用于上线前验证质量与风险。

### Evaluation and red teaming

- [Promptfoo](https://github.com/promptfoo/promptfoo) - 覆盖 Prompt、Agent 与 RAG 测试、红队和 CI/CD 的评测工具。 <sub>更新 2026-12-18 · ★ 28.6k · MIT</sub>
- [DeepEval](https://github.com/confident-ai/deepeval) - 活跃的 LLM 与 Agent 评测框架，可与 Langfuse、Phoenix 组成评测链路。 <sub>更新 2026-12-15 · ★ 20.3k · Apache-2.0</sub>
- [PyRIT](https://github.com/microsoft/PyRIT) - Microsoft 开源的生成式 AI 风险识别与红队框架。 <sub>更新 2026-12-18 · ★ 5.4k · MIT</sub>
- [garak](https://github.com/NVIDIA/garak) - NVIDIA 的 LLM 漏洞扫描器，覆盖提示注入、数据泄露和幻觉等探测。 <sub>更新 2026-12-17 · ★ 10.5k · Apache-2.0</sub>
- [AI Agent Evals](https://github.com/microsoft/ai-agent-evals) - 以 GitHub Action 形式运行 Agent 评测，展示评测进入 CI 的工程实践。 <sub>更新 2026-05-20 · ★ <1k · MIT</sub>

### Observability and tracing

- [Langfuse](https://github.com/langfuse/langfuse) - 面向 LLM 和 Agent 的 tracing、评估、提示词和数据集平台。 <sub>更新 2026-12-18 · ★ 38.8k · NOASSERTION</sub>
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) - AI 应用和 Agent 的可观测性与评估工具。 <sub>更新 2026-12-18 · ★ 12.7k · NOASSERTION</sub>
- [Opik](https://github.com/comet-ml/opik) - 通过追踪和自动评测，调试、评估和监控 LLM 应用、RAG 系统与 Agent 工作流。 <sub>更新 2026-12-18 · ★ 23.7k · Apache-2.0</sub>

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

## 09. Azure AI, Foundry and Copilot

微软云和 GitHub Copilot 生态的 Skills、MCP、Agent Framework、示例与开发工具。

### Official discovery portals / 官方项目发现入口

- [Azure-Samples](https://github.com/Azure-Samples) - Azure 官方样例组织页，用于发现更多服务样例。

### Skills and MCP extensions

- [Azure Skills](https://github.com/microsoft/azure-skills) - Azure Skills、Azure MCP 和 Foundry MCP 的综合入口。 <sub>更新 2026-12-17 · ★ 1.7k · MIT</sub>
- [Microsoft Skills](https://github.com/microsoft/skills) - Microsoft Foundry 与 Azure 开发的模块化 Agent Skills 集合。 <sub>更新 2026-12-17 · ★ 3.4k · MIT</sub>
- [GitHub Awesome Copilot](https://github.com/github/awesome-copilot) - GitHub 官方 Copilot Agents、Instructions、Skills、Hooks 和 Plugins 资源库。 <sub>更新 2026-12-18 · ★ 42.2k · MIT</sub>
- [Skills and MCPs](https://github.com/msftse-org/skills-and-mcps) - MAF Python SDK、Foundry Agents 和 MCP 实践示例。 <sub>更新 2026-03-11 · ★ <1k</sub>

### Agent SDKs and frameworks

- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) - Microsoft Agent Framework 的开发入口和示例。 <sub>更新 2026-12-18 · ★ <1k · MIT</sub>
- [Semantic Kernel](https://github.com/microsoft/semantic-kernel) - Microsoft 的模型、插件和 Agent 编排 SDK。 <sub>更新 2026-12-17 · ★ 28.9k · MIT</sub>
- [GitHub Copilot SDK](https://github.com/github/copilot-sdk) - 将 GitHub Copilot 能力集成到应用和自动化流程的 SDK。 <sub>更新 2026-12-18 · ★ 10.8k · MIT</sub>

### Foundry and Azure samples

- [Foundry Samples](https://github.com/microsoft-foundry/foundry-samples) - Microsoft Foundry 主线样例仓库，覆盖多语言与基础设施样例。 <sub>更新 2026-12-18 · ★ <1k · MIT</sub>
- [Azure AI Foundry Agents Samples](https://github.com/Azure-Samples/ai-foundry-agents-samples) - Foundry Agents 官方示例集合。 <sub>更新 2026-02-03 · ★ <1k · MIT</sub>
- [Python OpenAI Demos](https://github.com/Azure-Samples/python-openai-demos) - Python OpenAI、RAG、向量检索和混合检索示例。 <sub>更新 2026-12-03 · ★ <1k · MIT</sub>
- [Agent Playground](https://github.com/Azure-Samples/agent-playground) - 规划、编排、记忆、错误恢复和 Agent 通信 Playground。 <sub>更新 2026-04-21 · ★ <1k · MIT</sub>
- [Agent Framework Samples](https://github.com/kinfey/Agent-Framework-Samples) - Microsoft Agent Framework、GitHub Models 和 Foundry Agent Service 示例。 <sub>更新 2026-06-20 · ★ <1k · MIT</sub>
- [Azure AI Samples](https://github.com/Azure-Samples/azureai-samples) - Azure AI 官方社区样例入口，适合作为服务全景导航。 <sub>更新 2026-12-14 · ★ <1k · MIT</sub>

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

## 10. OPC and virtual teams

面向一人公司、AI 虚拟员工、角色分工和多 Agent 组织设计的项目。

### Virtual teams and role systems

- [Agency Agents](https://github.com/msitarzewski/agency-agents) - 带职责、沟通风格和交付物定义的专业角色库。 <sub>更新 2026-12-03 · ★ 176.7k · MIT</sub>
- [AGI-Super-Team](https://github.com/aAAaqwq/AGI-Super-Team) - 多角色、跨客户端的 AI 虚拟团队方案。 <sub>更新 2026-12-02 · ★ <1k · MIT</sub>
- [Kompany](https://github.com/Fei2-Labs/Kompany) - C-suite 角色、任务分类和多 Agent 协作方向。 <sub>更新 2026-12-12 · ★ <1k · AGPL-3.0</sub>
- [OPB-Skills](https://github.com/chendongqi/OPB-Skills) - 覆盖产品、研发、设计、营销和运营的虚拟团队 Skills。 <sub>更新 2026-02-11 · ★ <1k</sub>
- [ChatDev](https://github.com/OpenBMB/ChatDev) - 通过不同角色 Agent 模拟软件公司的协作式开发。 <sub>更新 2026-11-06 · ★ 35.0k · Apache-2.0</sub>

### Research references

- [MetaGPT](https://github.com/FoundationAgents/MetaGPT) - 使用角色分工模拟软件公司的多 Agent 框架。 <sub>更新 2026-01-21 · ★ 71.8k · MIT</sub>

### OPC collections

- [Awesome Solo AI](https://github.com/yerdaulet-damir/awesome-solo-ai) - 面向独立开发者和 Solopreneur 的 AI 工具与业务链路。 <sub>更新 2026-12-14 · ★ <1k · MIT</sub>

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

## 11. Learning, workshops and cookbooks

用于建立全局认知、学习路径和技术背景的资料与教程。

### Courses and tutorials

- [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) - Microsoft 提供的 12 课 AI Agent 入门课程。 <sub>更新 2026-12-13 · ★ 83.4k · MIT</sub>
- [Datawhale Self-LLM](https://github.com/datawhalechina/self-llm) - 中文大模型部署、使用和实践资料。 <sub>更新 2026-11-17 · ★ 33.0k · Apache-2.0</sub>
- [LLM Course](https://github.com/mlabonne/llm-course) - 通过路线图和 Colab 笔记本学习大语言模型的课程资源。 <sub>更新 2026-02-05 · ★ 85.8k · Apache-2.0</sub>
- [Hugging Face Diffusion Models Course](https://github.com/huggingface/diffusion-models-class) - Hugging Face 的扩散模型在线课程资料。 <sub>更新 2026-11-17 · ★ 4.4k · Apache-2.0</sub>
- [动手学大模型应用开发](https://github.com/datawhalechina/llm-universe) - 面向初学者的大模型应用开发教程。 <sub>更新 2026-11-25 · ★ 14.4k</sub>
- [Happy-LLM](https://github.com/datawhalechina/happy-llm) - 从原理到训练流程学习大语言模型的中文教程。 <sub>更新 2026-12-15 · ★ 35.4k · NOASSERTION</sub>
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook) - 使用 OpenAI API 的示例与实践指南。 <sub>更新 2026-12-18 · ★ 78.4k · MIT</sub>
- [Learn Claude Code](https://github.com/shareAI-lab/learn-claude-code) - 通过逐步实现理解 Coding Agent 架构和工具调用的教程项目。 <sub>更新 2026-11-15 · ★ 81.8k · MIT</sub>
- [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners) - 微软官方、体系化的生成式 AI 入门课程。 <sub>更新 2026-12-17 · ★ 125.6k · MIT</sub>
- [OpenAI Workshop](https://github.com/microsoft/OpenAIWorkshop) - 仍在维护的 OpenAI 与 Azure AI 工作坊，可作为入门课程之后的进阶路径。 <sub>更新 2026-12-12 · ★ <1k · MIT</sub>

### Reference collections

- [Awesome Generative AI](https://github.com/steven2358/awesome-generative-ai) - 生成式 AI 项目、工具和学习资源集合。 <sub>更新 2026-12-16 · ★ 12.9k · CC0-1.0</sub>
- [Awesome Generative AI Guide](https://github.com/aishwaryanr/awesome-generative-ai-guide) - 按使用、构建、理解和学习路径组织的生成式 AI 指南。 <sub>更新 2026-11-02 · ★ 30.7k · MIT</sub>
- [Awesome Artificial Intelligence](https://github.com/owainlewis/awesome-artificial-intelligence) - AI 课程、书籍、讲座、论文和工具入口。 <sub>更新 2026-08-15 · ★ 17.0k · MIT</sub>
- [Awesome LLM Papers](https://github.com/guyulongcs/Awesome-LLM-papers) - LLM 论文与主题精读索引。 <sub>更新 2026-12-12 · ★ <1k</sub>
- [Awesome ChatGPT Prompts](https://github.com/f/prompts.chat) - 提示词案例和基础参考。 <sub>更新 2026-12-16 · ★ 180.2k · NOASSERTION</sub>
- [Awesome ChatGPT Prompts Zh](https://github.com/PlexPt/awesome-chatgpt-prompts-zh) - 中文提示词案例集合。 <sub>已失效</sub>

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

## 12. Awesome collections

用于发现 AI 应用、Agent、Skills、MCP、Copilot、LLM 学习资料和个人业务工具的导航型仓库。这些项目本身是索引或资源目录，不等同于可直接运行的框架或应用。

### Awesome lists

- [Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps) - 可运行的 AI Agent、Agent Skills、RAG 和 LLM 应用集合。 <sub>更新 2026-12-18 · ★ 148.4k · Apache-2.0</sub>
- [Awesome AI Agents](https://github.com/e2b-dev/awesome-ai-agents) - AI Agent 项目、框架和应用发现入口。 <sub>更新 2026-12-05 · ★ 31.4k · NOASSERTION</sub>
- [Awesome Claude Skills](https://github.com/ComposioHQ/awesome-claude-skills) - Claude Skills 和相关资源的精选目录。 <sub>更新 2026-09-18 · ★ 81.8k</sub>
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills) - 跨 Agent 客户端的 Skills 发现与参考入口。 <sub>更新 2026-12-15 · ★ 38.2k · MIT</sub>
- [Awesome Skills](https://github.com/vivy-yi/awesome-skills) - 跨领域 Agent Skills 聚合列表。 <sub>更新 2026-06-07 · ★ <1k · MIT</sub>
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - MCP Server 发现目录。 <sub>更新 2026-12-16 · ★ 99.3k · MIT</sub>
- [Awesome RAG](https://github.com/brandonhimpfen/awesome-rag) - RAG 框架、向量数据库和检索工具发现入口。 <sub>更新 2026-12-07 · ★ <1k</sub>
- [Awesome Solo AI](https://github.com/yerdaulet-damir/awesome-solo-ai) - 面向独立开发者和 Solopreneur 的 AI 工具与业务链路。 <sub>更新 2026-12-14 · ★ <1k · MIT</sub>
- [Awesome Generative AI](https://github.com/steven2358/awesome-generative-ai) - 生成式 AI 项目、工具和学习资源集合。 <sub>更新 2026-12-16 · ★ 12.9k · CC0-1.0</sub>
- [Awesome Generative AI Guide](https://github.com/aishwaryanr/awesome-generative-ai-guide) - 按使用、构建、理解和学习路径组织的生成式 AI 指南。 <sub>更新 2026-11-02 · ★ 30.7k · MIT</sub>
- [Awesome Artificial Intelligence](https://github.com/owainlewis/awesome-artificial-intelligence) - AI 课程、书籍、讲座、论文和工具入口。 <sub>更新 2026-08-15 · ★ 17.0k · MIT</sub>
- [Awesome LLM Papers](https://github.com/guyulongcs/Awesome-LLM-papers) - LLM 论文与主题精读索引。 <sub>更新 2026-12-12 · ★ <1k</sub>
- [Awesome ChatGPT Prompts](https://github.com/f/prompts.chat) - 提示词案例和基础参考。 <sub>更新 2026-12-16 · ★ 180.2k · NOASSERTION</sub>
- [Awesome ChatGPT Prompts Zh](https://github.com/PlexPt/awesome-chatgpt-prompts-zh) - 中文提示词案例集合。 <sub>已失效</sub>
- [GitHub Awesome Copilot](https://github.com/github/awesome-copilot) - GitHub 官方 Copilot Agents、Instructions、Skills、Hooks 和 Plugins 资源库。 <sub>更新 2026-12-18 · ★ 42.2k · MIT</sub>

### Course collections

带有 `Course` 标识的学习资料合集，包含课程、分课时教程、学习路线和适合入门的系统实践；它们也可以按主题在其他分类中重复出现。

- [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) - Microsoft 提供的 12 课 AI Agent 入门课程。 <sub>更新 2026-12-13 · ★ 83.4k · MIT</sub>
- [MCP for Beginners](https://github.com/microsoft/mcp-for-beginners) - 面向 Model Context Protocol 的跨语言入门课程。 <sub>更新 2026-12-17 · ★ 17.9k · MIT</sub>
- [LLM Course](https://github.com/mlabonne/llm-course) - 通过路线图和 Colab 笔记本学习大语言模型的课程资源。 <sub>更新 2026-02-05 · ★ 85.8k · Apache-2.0</sub>
- [Hugging Face Diffusion Models Course](https://github.com/huggingface/diffusion-models-class) - Hugging Face 的扩散模型在线课程资料。 <sub>更新 2026-11-17 · ★ 4.4k · Apache-2.0</sub>
- [Datawhale Self-LLM](https://github.com/datawhalechina/self-llm) - 中文大模型部署、使用和实践课程资料。 <sub>更新 2026-11-17 · ★ 33.0k · Apache-2.0</sub>
- [动手学大模型应用开发](https://github.com/datawhalechina/llm-universe) - 面向初学者的大模型应用开发教程。 <sub>更新 2026-11-25 · ★ 14.4k</sub>
- [Happy-LLM](https://github.com/datawhalechina/happy-llm) - 从原理到训练流程学习大语言模型的中文教程。 <sub>更新 2026-12-15 · ★ 35.4k · NOASSERTION</sub>

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

## Watchlist

有独特价值，但维护活跃度或成熟度不足的项目。不进入推荐前列，仅供参考。

- [Awesome LLM](https://github.com/Hannibal046/Awesome-LLM) - LLM 学术、工程、部署和课程资源总览。 <sub>更新 2025-07-31 · ★ 27.6k · CC0-1.0</sub>
- [AgentVerse](https://github.com/OpenBMB/AgentVerse) - 用于多 Agent 模拟、研究和协作实验的平台。 <sub>更新 2024-09-09 · ★ 5.2k · Apache-2.0</sub>
- [STORM](https://github.com/stanford-oval/storm) - 通过多轮研究生成带引用知识文章的系统。 <sub>更新 2025-09-30 · ★ 32.1k · MIT</sub>
- [opc-skill](https://github.com/jiangye1314/opc-skill) - 面向中文一人公司的定位、验证、获客、交付和复盘流程。 <sub>更新 2026-05-05 · ★ <1k · NOASSERTION</sub>
- [opc-x](https://github.com/opc-x/opc-x) - 部门、原子技能和一人公司执行协议的组合设想。 <sub>更新 2026-10-23 · ★ <1k</sub>
- [solo-founder-os](https://github.com/alex-jb/solo-founder-os) - 面向独立创始人的角色、共享资料和 Agent 通信方案。 <sub>更新 2026-07-08 · ★ <1k · MIT</sub>

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

## Inclusion Criteria 收录标准

**优先收录**

- 与所属分类直接相关，主要面向 GenAI、Agent、Skills、MCP、Coding Agent、RAG 或 Copilot 生态。
- 公开可访问，并有文档、示例或可实际体验的安装方式。
- 有近期维护迹象。已归档的项目会被直接移除；长期无更新但仍有价值的项目可以放入 Watchlist。
- 能为个人开发者、超级个体或小型团队提供直接价值。

**通常不收录**

- 只有营销页面、等待名单或没有实际代码与文档的项目。
- 与主题无关的通用软件、一次性实验仓库，或同一项目的 fork、镜像。
- 含恶意代码、侵犯版权或明显误导的项目。

同一项目在同一分类内只出现一次；可符合多个分类时，以主要用途为准。第 12 类为导航型合集，允许与其他分类重复。

## Contributing 贡献指南

欢迎通过 Issue 或 Pull Request 推荐项目，请附上官方名称、仓库链接、建议分类（01–12）、一句话描述和收录理由。格式如下：

```markdown
- [Project Name](<repository-url>) - 一句话描述。
```

Stars 和更新时间由自动任务维护，请勿手动添加。

## Maintenance 维护说明

- [track-upstream](.github/workflows/track-upstream.yml) 工作流每天刷新各条目的更新时间、Stars 和许可证，并更新 Top 15 榜单。
- 请勿手动修改 `<!-- BEGIN:recent-updates -->` 与 `<!-- END:recent-updates -->` 之间的内容，以及条目行末的 `<sub>` 元信息。
- 脚本标注的失效链接和归档项目，处理前请先人工确认。
- 英文版 `README.md` 为主版本，中文版需同步维护条目描述。

## License and attribution

本仓库采用 [MIT License](LICENSE)。收录的外部项目，其代码、文档、图片和许可证归原作者所有，使用或再发布前请查看对应仓库。
