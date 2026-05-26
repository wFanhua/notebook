---
type: area
status: active
created: 2026-05-26
updated: 2026-05-26
tags:
  - type/area
  - topic/ai
---

# Agent Skills

这里维护不同 agent 下的 skills。每个 skill 单独一页，重点区分原版、微调版、差异和适用场景。

## 维护标准

这个区域被良好维护时，应该能快速回答：

- 某个 skill 的原版来自哪里。
- 当前使用的是原版、微调版，还是两者并存。
- 微调版改了什么，为什么改。
- 哪些 agent 正在使用它。
- 后续同步原版时，需要注意哪些冲突。

## Skill 清单

- 

## 记录方式

每个 skill 建议使用 [[Templates/Agent Skill]] 创建，并至少保留：

- 原版来源：仓库、路径、版本、更新时间。
- 微调版本：本地路径、维护人、更新时间。
- 差异摘要：只写会影响行为的变化。
- 适用 agent：列出 agent 名称和使用状态。
- 同步记录：每次从原版更新时追加一条记录。

## 状态约定

- `original`：只保留原版，没有本地改动。
- `tuned`：有本地微调，当前使用微调版。
- `forked`：微调幅度较大，后续应按 fork 维护。
- `deprecated`：不再推荐使用，但保留记录。

## 回顾节奏

- 每月：检查仍在使用的 tuned / forked skills 是否需要同步原版。
- 重要 agent 更新后：核对相关 skill 的原版变化。
- 行为异常时：回到对应 skill 页查看最近的差异和同步记录。

