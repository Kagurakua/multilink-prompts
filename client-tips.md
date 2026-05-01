# 各客户端使用技巧

> 在不同 AI 客户端中使用本工作流的实操技巧。

## Claude.ai 网页版

**优点**:Projects 功能可以保存 Prompt 模板,方便复用。
**技巧**:
- 把 5 个 Prompt 各自存为一个 Project 中的 Custom Instructions,新建对话时一键加载
- Workspace 中可以同时打开多个对话窗口(不同浏览器标签页),便于跨步骤复制粘贴
- 长输出可以直接 "Copy" 整段,不会被折叠

**Pro 用户额度提示**:
- 完整 5 步流程约消耗 10-15 条消息
- 5 小时窗口内的常规对话 + 完整流程 1-2 次,通常不会触顶
- 如果接近上限,Step 2/3 可以临时切到 GPT/Gemini

## Claude Desktop App

**优点**:跨对话粘贴比浏览器更顺畅,无需切换标签页。
**技巧**:
- macOS 上的 Spotlight 唤起更快,适合需要紧急做决策时
- 与 macOS 通用剪贴板配合,可以在 iPhone 复制问题 → Mac 粘贴执行

## ChatGPT 网页 / Desktop / Mobile

**优点**:Custom GPTs 是本工作流的最佳载体。
**技巧**:
- 把 5 个 Prompt 各自做成 5 个 GPTs(命名:"决策-保守""决策-激进"等)
- 每个 GPT 的 Instructions 直接放对应 Prompt 块,用户只需输入具体问题
- 移动端 GPTs 切换比反复粘贴 Prompt 体验好太多

**移动端语音输入**:
- ChatGPT iOS 的语音输入可以直接说出问题,然后选择对应的 GPT 处理
- Workflow B(简化流程)在车上、走路时可以纯语音完成

## Gemini 网页 / Android

**优点**:Gem(自定义助手)功能与 ChatGPT GPTs 类似。
**技巧**:
- Android 上可以从其他 app 直接 "分享" 文本到 Gemini,适合从邮件/文档触发决策
- Gemini Advanced 的长上下文窗口适合裁决步骤(粘贴大段上游输出)

## Claude / ChatGPT iOS App

**通用技巧**:
- iOS 14+ 通用剪贴板:Mac 复制 → iPhone 粘贴(反之亦然)
- 长按消息可以"复制"整段,跨对话粘贴
- 用 iOS 的"快捷指令"app 可以做一个"决策助手"快捷方式,自动打开对应 app + 预填 Prompt

**横屏模式**:
- 长 Prompt 在横屏下输入和审查更舒服
- iPad 上效果更佳,可以分屏对照两个对话

## Android 客户端

**通用技巧**:
- 多窗口模式可以同时打开两个对话(适合 Step 4 同时看 Step 1-3 输出)
- 剪贴板管理器(如 Clipper)可以保存多段历史粘贴,跨步骤切换更方便

## 本地 LLM(Ollama / LM Studio)

**Ollama**:
- 命令行直接 `ollama run gemma4:e4b` 即可
- 想保留对话历史可以配 Open WebUI 之类的前端
- 多个 Prompt 可以做成 shell 别名,如 `alias path-conservative='ollama run gemma4:e4b "你是保守推理者..."'`

**LM Studio**:
- 图形界面更友好,适合不熟命令行的用户
- 可以同时加载多个模型,在不同步骤间切换

**资源占用参考**(Apple Silicon / 量化版本):
- Gemma 4 E2B:~2GB 内存,响应最快,多模态能力齐全
- Gemma 4 E4B:~3GB 内存,响应快,质量优于 E2B
- Qwen 2.5 7B:~5-6GB 内存,响应中等
- Qwen 2.5 14B:~10-12GB 内存,响应较慢但质量高

## 跨设备工作流

最理想的场景:
1. **手机上**(等公交时)用 ChatGPT app 跑 Workflow B 简化版,得到初步推荐
2. **回家后**用 Mac 打开 Claude Desktop,跑 Workflow A 完整版细化
3. **隐私敏感问题**用本地 Ollama + Gemma 4 跑前三步,云端跑后两步

## 通用建议

**保存历史**:
- 重要决策的完整 5 步对话建议导出保存(Markdown 或 PDF)
- 后续如果决策结果与预期不符,可以回看哪一步出了问题
- 长期积累的"决策档案"会成为你最有价值的个人知识库

**避免依赖**:
- 工作流是辅助,不是替代。最终决策权和后果承担都在你
- 如果某次输出与你的强烈直觉冲突,要么是你的直觉抓到了模型没看见的东西,要么是问题本身需要重新提问
- 把工作流当作"严肃决策前的强制思考脚手架",而不是"决策外包"
