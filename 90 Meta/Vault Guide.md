---
type: guide
status: active
created: 2026-05-26
updated: 2026-05-26
tags:
  - meta/guide
---

# 仓库指南

## 核心原则

先收集，再澄清。这个系统应该帮助你工作和思考，而不是制造额外的整理负担。

## 目录规则

- `00 Inbox/`：临时收集箱。每日或每周处理。
- `10 Projects/`：有明确结果、下一步行动和完成标准的项目。
- `20 Areas/`：长期责任、标准、习惯和角色。
- `30 Resources/`：以后可能有用的参考资料。
- `40 Knowledge/`：解释概念、方法、原则或决策的长期笔记。
- `50 Ideas/`：灵感、假设、草稿和创意片段。
- `60 Journal/`：日记、周回顾和月回顾。
- `90 Meta/`：规则、索引、模板和 LLM 上下文。
- `99 Archive/`：已完成、暂停或不再活跃的内容。

## 收集流程

1. 不确定放哪里时，先放入 `00 Inbox/`。
2. 如果它有明确结果，移到 `10 Projects/`。
3. 如果它描述长期责任，移到 `20 Areas/`。
4. 如果它是参考资料，移到 `30 Resources/` 或 `Clippings/`。
5. 如果它是早期想法，移到 `50 Ideas/`。
6. 如果它变成可复用理解，整理或链接到 `40 Knowledge/`。

## 命名

- 使用容易读懂的标题。
- 日记和会议使用 `YYYY-MM-DD` 日期格式。
- 会议和事件笔记优先使用 `YYYY-MM-DD 主题`。
- 已被其他笔记链接的文件名尽量保持稳定。

## Frontmatter

推荐字段：

```yaml
---
type: project
status: active
created: 2026-05-26
updated: 2026-05-26
tags:
  - work/example
---
```

常用 `type`：

- `daily`
- `weekly`
- `monthly`
- `project`
- `area`
- `resource`
- `knowledge`
- `idea`
- `meeting`
- `guide`

常用 `status`：

- `active`
- `incubating`
- `reference`
- `done`
- `archived`

## 链接

- 当一个笔记能解释、支持或延伸另一个笔记时，添加链接。
- 链接前最好写一句简短上下文。
- 不必给每个关键词都加链接。

## 维护

每周和每月回顾时使用 [[90 Meta/Review Checklist]]。
