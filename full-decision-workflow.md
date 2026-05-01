# Workflow A:完整决策流程(5 步)

> 适用场景:重要决策、可以投入 15-30 分钟思考的问题
> 适用客户端:Claude.ai 网页 / ChatGPT 网页 / Gemini 网页 / Desktop App

## 流程总览

```
Step 1 (新对话) → 保守路径
Step 2 (新对话) → 激进路径
Step 3 (新对话) → 批判路径
Step 4 (新对话) → 红队对抗(粘贴 1-3 的输出)
Step 5 (新对话) → 综合裁决(粘贴 1-4 的全部输出)
```

⚠️ **关键纪律**:Step 1-3 必须在**互相隔离的对话**中执行。共用对话会让模型从前一条路径"偷看",破坏多链路独立性。

## 详细步骤

### Step 1:保守路径

1. 在 Claude.ai / ChatGPT / Gemini 中**开新对话**
2. 复制 [`prompts/01-conservative-path.md`](../prompts/01-conservative-path.md) 中的 Prompt 块到对话框
3. 在 Prompt 之后追加你的具体问题
4. 发送,等待模型按结构化输出
5. **保存输出**(复制到本地笔记或独立文档)

### Step 2:激进路径

1. **再开新对话**(不要复用 Step 1 的对话)
2. 复制 [`prompts/02-aggressive-path.md`](../prompts/02-aggressive-path.md) 中的 Prompt
3. 追加同样的问题
4. 发送,保存输出

### Step 3:批判路径

1. **再开新对话**
2. 复制 [`prompts/03-critical-path.md`](../prompts/03-critical-path.md) 中的 Prompt
3. 追加同样的问题
4. 发送,保存输出

### Step 4:红队对抗

1. **再开新对话**
2. 复制 [`prompts/04-red-team.md`](../prompts/04-red-team.md) 中的 Prompt
3. 在 Prompt 之后,**完整粘贴 Step 1、2、3 的三段输出**
4. 发送,保存输出

### Step 5:综合裁决

1. **再开新对话**
2. 复制 [`prompts/05-adjudicator.md`](../prompts/05-adjudicator.md) 中的 Prompt
3. 在 Prompt 之后,粘贴 Step 1-4 的**全部输出**
4. 发送,得到最终决策

## 跨模型混合使用建议

进阶用法:**不同步骤用不同模型**,利用各模型的强项:

| 步骤 | 推荐模型 | 原因 |
|------|----------|------|
| Step 1 保守 | Claude / GPT | 结构化输出稳定 |
| Step 2 激进 | Claude / Gemini | 探索性输出好 |
| Step 3 批判 | Claude | 元层面思考最强 |
| Step 4 红队 | Claude / GPT | 对抗性思维 |
| Step 5 裁决 | **Claude(强模型)** | 综合质量决定整体上限 |

实测中,Step 1-3 可以用本地模型(Gemma 4 / Qwen 等)以节省云端 quota,Step 4-5 用强模型保证关键质量。

## 时间预算

- 完整流程:15-25 分钟(含粘贴与思考)
- 如时间紧张,使用 [`quick-decision-workflow.md`](quick-decision-workflow.md)(3 步简化版)

## 常见问题

**Q:必须开 5 个新对话吗?能不能在同一对话里跑?**
A:Step 1-3 必须分开,这是方法论核心。Step 4-5 可以接在 Step 3 同一对话里(因为它们本来就需要看到上游输出)。但如果客户端有上下文限制(如手机端),建议全部分开。

**Q:Claude Pro 的对话有数量限制怎么办?**
A:Claude Pro 在 5 小时窗口内有消息上限。完整流程的 5 个对话约消耗 5-10 条消息,通常够用。如果接近上限,可以用 GPT-4o 跑 Step 2/3,Claude 跑 Step 1/4/5。

**Q:输出太长被客户端截断怎么办?**
A:在 Prompt 末尾追加"如果输出会超过 800 字,请分两次输出,第二次说'继续上次'"。
