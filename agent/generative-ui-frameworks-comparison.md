# 生成式 UI（Generative UI）主流开源框架对比总结

> 数据统计时间：2026 年 12 月（GitHub Stars 为公开仓库实时量级参考）

---

## 一、全量框架对比总表

| 框架 / 协议 | 所属赛道 | GitHub 仓库地址 | GitHub Stars | 开源协议 | 核心技术路线 / 格式 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OpenUI** | 声明式组件协议 | https://github.com/thesysdev/openui | ~24.6k | MIT | 自研流式 **OpenUI Lang** (DSL)，Token 极省，支持容错修复 | 高频流式生成、注重成本与首屏渲染速度 |
| **Vercel json-render** | 声明式组件协议 | https://github.com/vercel-labs/json-render | ~20.2k | Apache-2.0 | **JSON + Zod Schema** 约束，支持 Web、移动端、PDF/邮件/3D | 重度使用 TypeScript / Zod 的全栈应用 |
| **Google A2UI** | 声明式组件协议 | https://github.com/a2ui-project/a2ui | ~20.0k | Apache-2.0 | **JSONL** 扁平列表 + ID 引用增量更新，跨平台原生渲染 | 跨端（含 Flutter/SwiftUI/Compose）及多 Agent 协同 |
| **Tambo** | 声明式组件 SDK | https://github.com/tambo-ai/tambo | ~11.2k | MIT | React 组件注册表 + 流式状态同步 + 原生 MCP 集成（※托管云已关停，需自托管） | 需要原生 MCP 能力且可自托管的 React 项目 |
| **mdocUI** | 声明式组件协议 | https://github.com/mdocui/mdocui | 早期项目 (<100) | MIT | **Markdoc `{% %}`** 标签语法内嵌于 Markdown 流中 | Markdown 为主、穿插轻量交互组件的对话场景 |
| **CopilotKit** | 全栈 Agent UI 框架 | https://github.com/CopilotKit/CopilotKit | ~39.3k | MIT | 深度应用内副驾驶（In-app Copilot）+ 双向状态同步 + 审批流 | 在现有 SaaS / 业务系统中深度植入 AI 助手 |
| **Vercel AI SDK** | 全栈 AI 开发工具包 | https://github.com/vercel/ai | ~28.7k | Apache-2.0 | TypeScript 全栈标准套件，基于类型化 Tool Call 映射流式 UI | TypeScript/Next.js 生态统一模型调用与前端渲染 |
| **AG-UI Protocol** | Agent-前端通信协议 | https://github.com/ag-ui-protocol/ag-ui | ~23.3k | MIT | 标准化事件流（SSE/JSON Patch），连接后端 Agent 与前端界面 | 多后端 Agent 框架（LangGraph/CrewAI/ADK）对接 |
| **assistant-ui** | 对话外壳与原语库 | https://github.com/assistant-ui/assistant-ui | ~13.7k | MIT | 可组合 React 对话原语（Thread/Composer/分支管理）+ Tool UI | 快速构建类 ChatGPT 的生产级独立对话产品 |
| **Hashbrown** | 无头 Agent 前端框架 | https://github.com/liveloveapp/hashbrown | ~740 | MIT | Headless TypeScript 框架（Skillet Schema + 流式 JSON），专精 Angular & React | Angular 或 React 生态中保留原有设计系统的无头集成 |
| **MCP Apps** | 沙盒微应用标准 | https://github.com/modelcontextprotocol/ext-apps | ~3.3k | MIT | MCP 协议扩展，在对话中以隔离 `iframe` 渲染交互式 HTML/JS | 需要完全自由动态界面、不受预设组件库限制的场景 |

---

## 二、核心技术维度深度对比

### 1. 同赛道直接竞品（组件白名单 + 流式渲染）

| 对比维度 | OpenUI | Vercel json-render | Google A2UI |
| :--- | :--- | :--- | :--- |
| **输出格式** | OpenUI Lang（类声明式简洁 DSL） | 标准 JSON / JSON Patch 流 | JSONL（每行一条增量指令） |
| **Token 效率** | **极高**（较 JSON 方案可减少约 60%+ Token） | **一般**（嵌套字段名带来较多冗余） | **一般**（平铺消息结构有一定协议开销） |
| **支持前端框架** | React, Vue, Svelte, Angular, React Native, SwiftUI, Jetpack Compose | React, Vue, Svelte, Solid, React Native, Next.js, Three.js | React, Angular, Lit, Flutter, SwiftUI, Jetpack Compose |
| **核心优势** | 省 Token、首屏极快、内置 Gateway 容错与单行隔离渲染 | 依托 Zod 强类型校验、支持导出独立代码及非 Web 媒介 | 面向多 Agent 互操作设计、原生移动端支持最完善 |
| **主要局限** | 需引入专属 DSL 解析器，模型需依赖系统提示词学习语法 | 长输出时延迟与 Token 成本较高 | 协议概念较重，上手门槛高于轻量库 |

### 2. 全栈框架与对话外壳定位差异

* **只想解决“模型怎么吐出受控 UI 组件”**：优先从 **OpenUI**、**json-render**、**A2UI** 中选型。
* **需要完整的“聊天气泡、历史线程、消息重试、代码高亮”**：直接选用 **assistant-ui** 或 **Vercel AI SDK**，再在具体 Tool 渲染层嵌入上述组件协议。
* **需要让 AI 接管现有业务页面状态、执行前端动作并支持人工审批（HITL）**：首选 **CopilotKit** 搭配 **AG-UI** 协议。
* **不限制组件范围，允许模型现场写 HTML/JS 小应用**：采用 **MCP Apps**（沙盒隔离）。

---

## 三、选型决策速查指南

1. **追求极致推理成本与流式响应速度** $ightarrow$ 选 **OpenUI**（`thesysdev/openui`）
2. **重度 TypeScript / Next.js / Zod 技术栈** $ightarrow$ 选 **Vercel json-render**（`vercel-labs/json-render`）或 **Vercel AI SDK**（`vercel/ai`）
3. **跨平台原生应用（Flutter / iOS / Android）或多 Agent 协同** $ightarrow$ 选 **Google A2UI**（`a2ui-project/a2ui`）
4. **现有 SaaS 产品内嵌智能副驾驶（Copilot）** $ightarrow$ 选 **CopilotKit**（`CopilotKit/CopilotKit`）+ **AG-UI**（`ag-ui-protocol/ag-ui`）
5. **快速上线类 ChatGPT 独立对话产品** $ightarrow$ 选 **assistant-ui**（`assistant-ui/assistant-ui`）
6. **企业级 Angular 现有项目接入生成式 UI** $ightarrow$ 选 **Hashbrown**（`liveloveapp/hashbrown`）或 **Google A2UI**
