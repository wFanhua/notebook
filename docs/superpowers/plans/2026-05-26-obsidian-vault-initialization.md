# Obsidian 仓库初始化实施计划

> **给 agentic worker：** 推荐使用 `superpowers:subagent-driven-development` 或 `superpowers:executing-plans` 按任务执行。本计划使用复选框语法追踪步骤。

**目标：** 将 Obsidian 仓库初始化为混合型 PARA、日志、灵感和知识系统，并提供人工入口与 LLM 入口。

**架构：** 使用普通 Markdown 文件夹和模板，不依赖社区插件。用户从 `00 Home.md` 开始导航；LLM 从 `README.md`、`AGENTS.md` 和 `90 Meta/LLM Context.md` 开始理解仓库。

**技术栈：** Obsidian 兼容 Markdown、YAML frontmatter、文件系统目录。

---

## 文件结构

- 创建目录：`00 Inbox/`、`10 Projects/`、`20 Areas/`、`30 Resources/`、`40 Knowledge/`、`50 Ideas/`、`60 Journal/Daily/`、`60 Journal/Weekly/`、`60 Journal/Monthly/`、`90 Meta/`、`99 Archive/`、`Templates/`。
- 创建 `00 Home.md` 作为日常仪表盘。
- 创建 `README.md` 作为仓库概览。
- 创建 `AGENTS.md` 作为 LLM 操作约定。
- 创建 `90 Meta/Vault Guide.md` 作为仓库约定。
- 创建 `90 Meta/LLM Context.md` 作为助手上下文。
- 创建 `90 Meta/Tag Guide.md` 作为轻量标签规范。
- 创建 `90 Meta/Review Checklist.md` 作为定期维护清单。
- 在 `Templates/` 中创建日记、周回顾、月回顾、项目、领域、灵感、知识和会议模板。

### 任务 1：创建目录骨架

**文件：**
- 创建：`00 Inbox/`
- 创建：`10 Projects/`
- 创建：`20 Areas/`
- 创建：`30 Resources/`
- 创建：`40 Knowledge/`
- 创建：`50 Ideas/`
- 创建：`60 Journal/Daily/`
- 创建：`60 Journal/Weekly/`
- 创建：`60 Journal/Monthly/`
- 创建：`90 Meta/`
- 创建：`99 Archive/`
- 创建：`Templates/`

- [x] **步骤 1：创建目录**

运行：

```bash
mkdir -p "00 Inbox" "10 Projects" "20 Areas" "30 Resources" "40 Knowledge" "50 Ideas" "60 Journal/Daily" "60 Journal/Weekly" "60 Journal/Monthly" "90 Meta" "99 Archive" "Templates"
```

预期：命令退出码为 0。

- [x] **步骤 2：验证目录存在**

运行：

```bash
find . -maxdepth 2 -type d -print
```

预期：输出包含本任务列出的所有目录。

### 任务 2：创建用户和 LLM 入口文件

**文件：**
- 创建：`00 Home.md`
- 创建：`README.md`
- 创建：`AGENTS.md`

- [x] **步骤 1：创建 `00 Home.md`**

写入一个仪表盘，链接到收件箱、活跃项目、领域、日志、灵感、知识、资料和 Meta 页面。

- [x] **步骤 2：创建 `README.md`**

写入简短仓库概览，说明用途、目录职责和日常流程。

- [x] **步骤 3：创建 `AGENTS.md`**

写入助手规则：先读关键上下文文件、保留用户内容、优先链接和摘要、除非要求不要使用插件语法、保持 Markdown 简洁。

- [x] **步骤 4：验证入口文件**

运行：

```bash
test -f "00 Home.md" && test -f README.md && test -f AGENTS.md
```

预期：命令退出码为 0。

### 任务 3：创建 Meta 指南

**文件：**
- 创建：`90 Meta/Vault Guide.md`
- 创建：`90 Meta/LLM Context.md`
- 创建：`90 Meta/Tag Guide.md`
- 创建：`90 Meta/Review Checklist.md`

- [x] **步骤 1：创建仓库指南**

写入目录规则、命名规则、frontmatter 约定和收集流程。

- [x] **步骤 2：创建 LLM 上下文**

写入面向助手的仓库地图、偏好行为和当前设置日期。

- [x] **步骤 3：创建标签指南**

写入状态、场景和主题标签的轻量分类。

- [x] **步骤 4：创建回顾清单**

写入每周和每月维护清单。

- [x] **步骤 5：验证 Meta 文件**

运行：

```bash
test -f "90 Meta/Vault Guide.md" && test -f "90 Meta/LLM Context.md" && test -f "90 Meta/Tag Guide.md" && test -f "90 Meta/Review Checklist.md"
```

预期：命令退出码为 0。

### 任务 4：创建模板

**文件：**
- 创建：`Templates/Daily Note.md`
- 创建：`Templates/Weekly Review.md`
- 创建：`Templates/Monthly Review.md`
- 创建：`Templates/Project.md`
- 创建：`Templates/Area.md`
- 创建：`Templates/Idea.md`
- 创建：`Templates/Knowledge Note.md`
- 创建：`Templates/Meeting Note.md`

- [x] **步骤 1：创建模板**

写入普通 Markdown 模板，包含 YAML frontmatter、链接、清单和适合各类笔记的提示。

- [x] **步骤 2：验证模板**

运行：

```bash
find Templates -maxdepth 1 -type f -name "*.md" -print
```

预期：输出包含本任务列出的八个模板文件。

### 任务 5：最终验证

**文件：**
- 读取：所有新建 Markdown 文件。

- [x] **步骤 1：验证没有未完成标记**

运行：

```bash
rg -n "T[B]D|TO[D]O|FIX[M]E|填[充]|待[补]|占[位]" .
```

预期：初始化文件中没有命中。

- [x] **步骤 2：验证必需文件**

运行：

```bash
find . -maxdepth 3 -type f -name "*.md" -print
```

预期：输出包含设计文档、实施计划、入口文件、Meta 指南和八个模板。

- [x] **步骤 3：报告 Git 状态**

运行：

```bash
git status --short
```

预期：如果当前不是 Git 仓库，明确报告；除非用户明确要求，不主动初始化 Git。
