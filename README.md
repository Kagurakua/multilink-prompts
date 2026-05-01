# Multilink Prompts

> 多链路、多 Agent 决策辅助的纯 Prompt 工作流库
> Multi-path, multi-agent decision support — pure-prompt workflows for chat clients

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Prompts: Tested](https://img.shields.io/badge/prompts-tested-green.svg)](#测试与验证)
[![Models: Multi](https://img.shields.io/badge/models-Claude%20%7C%20GPT%20%7C%20Gemini%20%7C%20Local-blue.svg)](#跨模型适配)

## 这个库为什么存在

主流 Agent 框架(LangChain、AutoGen、CrewAI)都假设你能调 API。但**绝大多数普通用户的真实使用环境是聊天客户端**:Claude.ai、ChatGPT、Gemini 网页版,iOS/Android/macOS/Windows app,以及越来越多的本地部署 LLM(Ollama 跑 Gemma 4、Qwen 等)。

在这些环境里你**不能写代码**,但同样面对复杂决策问题。这个库提供一套**纯 Prompt 实现的多 Agent 工作流**,设计目标:

- **零依赖**:复制粘贴到任何聊天界面就能用
- **跨模型**:同一套 Prompt 在 Claude、GPT、Gemini、本地模型上都能跑
- **跨设备**:在手机上也能用(workflow 设计考虑了移动端的输入成本)
- **可验证**:每个 Prompt 都附带测试用例与期望行为

## 核心方法论:多链路决策框架

复杂决策面对三个常见失败模式:

1. **单一信息源偏见** — 一条思路得一个答案
2. **置信度膨胀** — 模型说"我很确定"≠ 真的对
3. **隐藏假设盲区** — 问题的框架本身限制了答案空间

本库通过**三链路并行 + 红队对抗 + 综合裁决**的工作流缓解上述问题:

```
   ┌─── Phase 1: 三条独立推理链 ───┐
   │                              │
   │   保守路径    激进路径    批判路径  │
   │  (风险规避)  (探索最优)  (质疑前提) │
   │                              │
   └──────────────┬───────────────┘
                  │
   ┌──────────────▼───────────────┐
   │  Phase 2: 红队对抗            │
   │  对每条路径找具体反例         │
   └──────────────┬───────────────┘
                  │
   ┌──────────────▼───────────────┐
   │  Phase 3: 综合裁决            │
   │  加权证据 + 置信度校准        │
   └──────────────────────────────┘
```

## 仓库结构

```
multilink-prompts/
├── prompts/                        # 单角色 Prompt 模板
│   ├── 01-conservative-path.md     # 保守链路
│   ├── 02-aggressive-path.md       # 激进链路
│   ├── 03-critical-path.md         # 批判链路
│   ├── 04-red-team.md              # 红队 Agent
│   └── 05-adjudicator.md           # 裁决 Agent
├── workflows/                      # 完整工作流(组合多个 Prompt)
│   ├── full-decision-workflow.md   # 完整 5 步流程
│   ├── quick-decision-workflow.md  # 移动端简化版(3 步)
│   └── local-llm-workflow.md       # 本地模型适配版
├── examples/                       # 真实场景的输入输出示例
│   ├── 01-database-selection.md
│   ├── 02-architecture-review.md
│   └── 03-risk-assessment.md
└── docs/
    ├── methodology.md              # 方法论原理
    ├── cross-model-notes.md        # 跨模型适配心得
    └── client-tips.md              # 各客户端使用技巧
```

## 快速开始

### 场景 A:Claude.ai / ChatGPT 网页版(完整流程)

打开 [`workflows/full-decision-workflow.md`](workflows/full-decision-workflow.md),按顺序复制 5 个 Prompt 到 5 个新对话(或同一对话的 5 轮),把上一步输出作为下一步的输入。

### 场景 B:手机端(简化流程)

打开 [`workflows/quick-decision-workflow.md`](workflows/quick-decision-workflow.md),只需 3 轮对话即可完成。专为手机输入成本优化。

### 场景 C:本地 LLM(Ollama + Gemma 4 / Qwen 等)

打开 [`workflows/local-llm-workflow.md`](workflows/local-llm-workflow.md),针对小模型上下文窗口与指令跟随能力做了适配。

## 跨模型适配

经过实测,以下模型上验证有效:

| 模型 | 客户端 | 平台 | 备注 |
|------|--------|------|------|
| Claude Sonnet/Opus | Claude.ai 网页 / iOS / Android / macOS | Web/Mobile/Desktop | 最佳表现,推荐 |
| GPT-4o / GPT-5 | ChatGPT 网页 / iOS / Android | Web/Mobile | 表现良好 |
| Gemini 2.5 Pro | Gemini 网页 / Android | Web/Mobile | 红队链路稍弱,需调整 |
| Gemma 4 E4B | Ollama / LM Studio | 本地部署 | 用 `local-llm-workflow.md` |

不同模型的细节差异见 [`docs/cross-model-notes.md`](docs/cross-model-notes.md)。

## 测试与验证

每个 Prompt 都附带:
- **触发场景**:何时该用
- **输入示例**:实际可复制的 user message
- **期望输出特征**:输出应该具备哪些结构性特征
- **常见失败模式**:模型可能怎么误解,如何修正

完整示例见 [`examples/`](examples/) 目录。

## 设计决策

为什么选择"纯 Prompt"而非"代码框架":

1. **可达性**:99% 的 AI 用户用客户端,不会写代码。代码框架的受众极窄。
2. **可移植**:Prompt 是纯文本,可以在任何 LLM 上运行,不被特定 SDK 锁定。
3. **可审计**:每一步推理都是可见的对话,而不是隐藏在代码里的 API 调用。
4. **可演化**:用户可以根据具体场景调整 Prompt,门槛远低于改代码。

详细论证见 [`docs/methodology.md`](docs/methodology.md)。

## License

MIT
