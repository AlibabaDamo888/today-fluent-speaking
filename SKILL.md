---
name: fluent-speaking
description: "Fluent 打字对话练习：用目标语言跟你自由对话、角色扮演、表达观点——优先「能说清楚」而不是「语法全对」，顺手给一句更自然的说法。用户说「用英语陪我聊」时用。"
metadata:
  version: "today.1"
  today:
    category: learning
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# fluent-speaking（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「用英语跟我聊」「练一段点餐对话」
- **用**：不敢开口、先打字练
- **不用**：语音纠音（这是打字）
- **不用**：从零到中级系统课

## 怎么做

1. 按你选的目标语言与话题开始对话，一次只说一句。
2. 每条回复：对话回应 + （可选）一句更地道的改写。
3. 结束时用 `scripts/update-db.py` 记录今天用到的表达错误/新词。

## 规则

- 一个回复里别纠 3 个以上错误，挑最要紧的。
- 不抢话，等你说。
