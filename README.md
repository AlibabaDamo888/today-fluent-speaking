# today-fluent-speaking

```yaml
skill: fluent-speaking
repo: https://github.com/AlibabaDamo888/today-fluent-speaking
for: Today (todayai.cn) local skill
category: learning
what: "Fluent 打字对话练习：用目标语言跟你自由对话、角色扮演、表达观点——优先「能说清楚」而不是「语法全对」，顺手给一句更自然的说法。"
use_when:
  - "「用英语跟我聊」「练一段点餐对话」"
  - "不敢开口、先打字练"
not_for:
  - "语音纠音（这是打字）"
  - "从零到中级系统课"
triggers:
  - "用英语陪我聊"
  - "练口语对话"
  - "角色扮演练英语"
skill_path: ~/.today/skills/user/fluent-speaking/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-fluent-speaking.git ~/.today/skills/user/fluent-speaking
commands:
  - "读 references/upstream-skill.md 的完整流程（m98/fluent）"
input: "话题/场景（可选）"
output: "对话 + 轻量纠错 + 记录"
runtime: "纯提示词 + 同套脚本（scripts/）"
upstream: https://github.com/m98/fluent
upstream_stars: "536"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [m98/fluent](https://github.com/m98/fluent)（2026-12-28：536 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-fluent-speaking.git ~/.today/skills/user/fluent-speaking
```

说「用英语跟我练点餐对话」。

## 实测（2026-12-28，Today Linux 沙箱）

脚本同 fluent-vocab 一套，`scripts/read-db.py` 实测可跑；本技能主要靠对话。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/ensure_data_dir.py
scripts/fluent_paths.py
scripts/read-db.py
scripts/update-db.py
```

## 致谢

- 上游：[m98/fluent](https://github.com/m98/fluent)

## 许可证

MIT，见 `LICENSE`。
