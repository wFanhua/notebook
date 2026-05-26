# Obsidian 仓库初始化设计

日期：2026-05-26
仓库：`/Users/wangfanhua/Knowledge/knowledge`

## 目标

将这个 Obsidian 仓库初始化为一个混合型个人知识系统，用于存储工作、生活、灵感和可复用知识。系统要适合日常人工使用，也要方便 LLM 阅读、写作和后续维护。

## 选定方案

采用混合结构：

- 用 PARA 管理行动和责任。
- 用 Journal 目录承载日记、周回顾和月回顾。
- 用 Ideas 与 Knowledge 目录分别保存创意捕捉和长期思考。
- 用 Meta 文件保存仓库约定和 LLM 上下文。

初始设置不依赖 Obsidian 社区插件。Dataview、自动化或任务看板可以后续再添加。

## 目录结构

```text
00 Home.md
00 Inbox/
10 Projects/
20 Areas/
30 Resources/
40 Knowledge/
50 Ideas/
60 Journal/
90 Meta/
99 Archive/
Clippings/
Templates/
README.md
AGENTS.md
```

## 目录职责

- `00 Home.md`：日常使用的总入口和导航页。
- `00 Inbox/`：未处理内容的临时收集箱。
- `10 Projects/`：有明确结果的活跃项目。
- `20 Areas/`：长期责任和维护标准。
- `30 Resources/`：参考资料和支持信息。
- `40 Knowledge/`：概念、方法、原则和可复用笔记。
- `50 Ideas/`：灵感、片段、假设和创意起点。
- `60 Journal/`：日记、周回顾和月回顾。
- `90 Meta/`：仓库规则、索引、LLM 上下文和维护说明。
- `99 Archive/`：不再活跃的项目、领域和旧内容。
- `Clippings/`：已有的外部剪藏位置。
- `Templates/`：可复用模板。

## 起步文件

- `00 Home.md`
- `README.md`
- `AGENTS.md`
- `90 Meta/Vault Guide.md`
- `90 Meta/LLM Context.md`
- `90 Meta/Tag Guide.md`
- `90 Meta/Review Checklist.md`

## 模板

- `Templates/Daily Note.md`
- `Templates/Weekly Review.md`
- `Templates/Monthly Review.md`
- `Templates/Project.md`
- `Templates/Area.md`
- `Templates/Idea.md`
- `Templates/Knowledge Note.md`
- `Templates/Meeting Note.md`

## 命名与元数据

文件名应清晰可读。日记和会议笔记优先使用 `YYYY-MM-DD` 日期格式。

推荐 frontmatter 字段：

- `type`：笔记类型，例如 `project`、`area`、`idea`、`knowledge`、`daily`、`meeting`。
- `status`：`active`、`incubating`、`reference`、`archived` 或 `done`。
- `created`：`YYYY-MM-DD`。
- `updated`：`YYYY-MM-DD`。
- `tags`：简洁的主题标签。

## LLM 友好规则

- LLM 在做大范围修改前应先阅读 `AGENTS.md`、`README.md` 和 `90 Meta/LLM Context.md`。
- 保留用户原文。
- 优先补充链接和简短摘要，不要随意重组大量笔记。
- 除非用户要求，不要在核心模板中加入依赖插件的语法。
- 保持元数据一致，并确保 Markdown 可被普通阅读器理解。

## 成功标准

- 仓库同时具备适合用户和 LLM 的清晰入口。
- 初始结构能支持工作、生活、灵感和长期知识。
- 模板能帮助快速收集和回顾，且不依赖插件。
- 规则足够轻量，系统可以自然生长。
