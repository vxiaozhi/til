# Coding Agent

## 常见Coding Agent产品

三种形态： CLI 桌面 VSCode插件

### 开源

JS：

- [cline](https://github.com/cline/cline)
- [Roo](https://github.com/RooCodeInc/Roo-Code)
- [CodeBuddy]()
- [trae-agent](https://github.com/bytedance/trae-agent) 字节开源 编程 Agent
- [Qwen Code](https://github.com/QwenLM/qwen-code) 阿里开源：Qwen Code是一款基于Gemini CLI 改造的强大命令行AI工作流工具，特别针对Qwen3-Coder模型进行了优化。它通过先进的代码理解能力、自动化任务处理和智能辅助功能，显著提升您的开发工作效率。
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) Google开源：Gemini CLI 是一款开源人工智能代理，能将 Gemini 的强大功能直接引入您的终端。它提供轻量级的 Gemini 访问方式，让您的指令能以最直接的路径抵达我们的模型。
- [open code](https://github.com/sst/opencode) The open source AI coding agent.
- [ Continue.dev](https://github.com/continuedev/continue) 作为一个开源的AI编码助手，主要以VS Code和JetBrains扩展的形式存在，同时也提供CLI支持[14]。目前在 github 开源项目[44] 上有 30K star（截至2025-11-25）。该工具的核心价值主张是允许用户将任何LLM作为AI编码助手，支持云端和本地模型的灵活配置。其CLI模式可以作为编码Agent在文本用户界面（TUI）中运行，或在无头模式下运行后台Agent.

Python:

- [Aider](https://github.com/Aider-AI/aider) 作为开源CLI AI Agent工具的先驱，由Paul Gauthier开发，其GitHub仓库拥有38.4k星标，表明其在开发者社区中的高度认可[7]。该工具的核心设计理念是与本地文件和Git仓库的紧密协作，支持全仓库感知和多文件编辑功能，这使得它在处理复杂项目结构时具有显著优势。

Go版本:

- [open code](https://github.com/opencode-ai/opencode) A powerful AI coding agent. Built for the terminal.

Rust:

- [Warp](https://github.com/warpdotdev/Warp) 作为一款基于Rust构建的现代化终端，通过AI技术的深度集成重新定义了命令行体验。其AI Agent模式于2024年6月17日发布，目前在 github [42]上有25.3K star（截至2025-11-25）。Warp的设计理念是将LLM直接嵌入终端，以支持多步工作流和复杂任务的自动化执行。
- [Block Goose](https://github.com/block/goose)  是由Block公司（前身为Square）开源团队开发的AI Agent工具，于2024年11月20日发布v1.15.0版本[17]。目前在 github 开源项目[45] 上有 22.4K star。该工具的设计理念是通过在本地机器上运行，为用户提供隐私和控制兼备的自动化任务能力。Goose支持多种语言模型，包括GPT、Sonnet 3.5和Mistral AI等，展现了良好的模型兼容性。
- [OpenAI Codex CLI](https://github.com/openai/codex) Codex CLI 是来自 OpenAI 的强大编程 Agent，在本地计算机上运行，旨在通过智能代码理解、生成和执行能力来增强你的开发工作流程。Codex 采用基于 Rust 的核心架构，并通过 TypeScript SDK 集成实现可扩展性，同时提供交互式和非交互式模式以实现灵活的自动化。

## Claude Code

Spec 编程本质是基于 [claude-code](https://github.com/anthropics/claude-code) 的 Command 机制实现的， 这里介绍更多 Claude command 相关资料：

- [claude-code 使用指南](https://github.com/zebbern/claude-code-guide)
- [claude-code-tips](https://github.com/ykdojo/claude-code-tips)
- [What makes Claude Code so damn good (and how to recreate that magic in your agent)!?](https://minusx.ai/blog/decoding-claude-code/)  是什么让Claude Code如此出色（以及如何在你的智能体中重现这种魔力）？！
- [我的 Claude Code 实战经验：深度使用每个功能 [译]](https://www.ginonotes.com/posts/how-i-use-every-claude-code-feature)
- [掌握 Claude Code / 命令：让 AI 成为你的开发利器](https://feisky.xyz/posts/2025-07-01-claude-code-slash-command/)
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) 这是一份精选列表，包含斜杠命令、CLAUDE.md文件、命令行工具及其他资源与指南，旨在提升您的Claude代码工作流效率、生产力及使用体验。
- [SuperClaude_Framework](https://github.com/SuperClaude-Org/SuperClaude_Framework) SuperClaude是一个元编程配置框架，通过行为指令注入与组件编排技术，将Claude代码转化为结构化开发平台。该框架配备强大工具与智能代理，能够提供系统化的工作流自动化解决方案。
- [claude-code-subagents-collection](https://github.com/davepoon/claude-code-subagents-collection) Claude Code专属AI子代理与斜杠指令全集，集成领域专家知识与强大自动化功能，全面提升开发工作流效率。
- [Claude Code Slash Commands](https://github.com/wshobson/commands) 一套专为Claude Code打造的生产级斜杠命令全集，为现代软件开发提供智能自动化与多智能体编排能力。
- [Claude-Command-Suite](https://github.com/qdhenry/Claude-Command-Suite) Claude Command Suite是一款开发工具包，提供148+条斜杠命令、54个AI智能体、Claude代码技能以及面向软件工程任务的自动化工作流。该套件通过结构化、可重复的工作流程，覆盖代码审查、测试部署、业务场景建模及GitHub-Linear同步等功能。
  
### 商业化

- [Anthropic Claude Code]()
- [CodeBuddy]()
- [Cursor](https://cursor.com/cn/agents)

## Gemini CLI

- [深入解析：Gemini CLI源码解析：Agent与上下文管理实现细节](https://www.cnblogs.com/yjbjingcha/p/19074738)
- [深入AI Agent内核：Google gemini-cli 源码深度解构](https://zhuanlan.zhihu.com/p/1976305837011116648)
  
## AI Gateway

LLM网关：
- [litellm]()
- [bifrost]()

聚合LLM用于Coding Agent：
- [cc-switch]()
- [yetone/magpie](https://github.com/yetone/magpie)  一天发布上百个版本，搭建harness的思路值得借鉴学习。
- [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) 

## Coding Agent与 Git 集成

- [entireio/cli](https://github.com/entireio/cli) Entire CLI 是一款精密的开发者工具，它与你的 git 工作流无缝集成，用于在编码过程中捕获和管理 AI agent 会话。它会为代码在仓库中的编写方式创建索引记录，使你能够了解代码变更背后的完整上下文——从最初的提示词到最终提交。

## 人与 Coding Agent 协作组成团队（搭建AI Native）

团队协作SDD：
- [multica](https://github.com/multica-ai/multica)
- [openspec](https://github.com/Fission-AI/OpenSpec)
- [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)
  
Leader拆解任务分发到多Woker执行：
- [herdr-hybrid](https://github.com/wangfan1998-github/herdr-hybrid)
- [awslabs/cli-agent-orchestrator](https://github.com/awslabs/cli-agent-orchestrator) CAO（读作 "kay-oh"）是一个轻量的本地编排器，位于你和常用 CLI 编程 Agent 之间。你不再只能一次运行一个 Agent，而是可以让 supervisor Agent 启动、发送消息并协调多个 worker Agent。每个 worker 都是真实的 CLI 工具（如 Claude Code、Kiro、Codex 等），运行在自己的 tmux 终端里。

Agent编排：
- [orca](https://github.com/stablyai/orca)
- [t3code](https://github.com/pingdotgg/t3code)
- [herdr](https://github.com/herdrdev/herdr)

其它：
- [vibe-kanban](https://github.com/BloopAI/vibe-kanban/)
- [hermes](https://github.com/NousResearch/hermes-agent)
- [gastown](https://github.com/gastownhall/gastown)
- [cc-connect](https://github.com/chenhg5/cc-connect)
- [buzz](https://github.com/block/buzz)
- [deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype) DeepSeek SuperAgent设计原型

## Agent递归自我改进相关项目
- [google-research/harness2](https://github.com/google-research/harness2)  Harness² 是由 Google Cloud AI Research 与西北大学联合开源的一个即插即用的递归智能体脚手架（Harness）优化框架。它的核心理念是：无需更改大模型权重，也无需人工提供标准答案或评估器，让 AI 智能体在面对全新任务时，能够自动重写并优化自己周围的“脚手架配置”（系统提示词、工具、技能等），从而实现自我演进。
- [CosmosMind-ai/RSI-Harness](https://github.com/CosmosMind-ai/RSI-Harness) 把 agent 的 harness 变成一个可以版本化、可以分享、可以自动生成的对象。 基于 Pi coding agent， 加上一层叫 Genome 的配置层。一个 Genome 是一份完整、自洽、可交付的 agent harness 配置——system prompt、工具集、skill、MCP server、extension、运行时策略、 记忆、快捷键、主题，全部在一个目录里。换场景就是换 Genome。

## 超高人气skill
- [mattpocock/skills](https://github.com/mattpocock/skills)
    - [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md)
