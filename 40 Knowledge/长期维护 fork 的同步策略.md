---
type: knowledge
status: active
created: 2026-05-26
updated: 2026-05-26
tags:
  - type/knowledge
  - engineering/git
---

# 长期维护 fork 的同步策略

## 摘要

长期维护另一个团队产品的 fork 时，不建议把裸 `diff/patch` 当作主流程。更稳的做法是把上游同步和团队改动拆开管理：保留干净的上游镜像分支，在团队主分支上承载产品化改动，并通过同步分支、PR/MR 和 CI 定期合入上游。

## 核心判断

- `diff/patch` 适合一次性移植、离线传输、跨仓库交付或应急修补。
- 长期维护 fork 时，主流程应该依赖 Git 的分支、提交、remote、merge/rebase 和 review 机制。
- 对团队共享主分支，优先用 `merge` 同步上游，因为它不重写已经共享的历史。
- 个人或短期 feature 分支可以 `rebase` 到最新主线，以保持提交清晰。
- 开启 `rerere` 可以减少长期 fork 中重复解决冲突的成本。

## 推荐分支模型

```text
upstream/main        对方团队原始仓库，只读跟踪
vendor/main          你们仓库里的上游镜像分支，保持干净
team/main            你们团队产品主分支，包含自研功能
feature/xxx          你们团队日常功能分支
sync/upstream-日期   每次同步上游时开的同步分支
```

这个模型的关键是：`vendor/main` 只表达“上游是什么”，`team/main` 表达“我们在上游基础上做了什么”。同步上游时不要直接把所有变化混进团队主线，而是开一个 `sync/upstream-日期` 分支处理冲突、跑 CI、发起 PR/MR。

## 基本流程

日常设置：

```bash
git remote add upstream <对方团队仓库地址>
git remote -v

git config --global rerere.enabled true
```

第一次建立上游镜像和团队主分支：

```bash
git fetch upstream

git checkout -b vendor/main upstream/main
git push origin vendor/main

git checkout -b team/main vendor/main
git push -u origin team/main
```

团队功能开发：

```bash
git checkout team/main
git checkout -b feature/foo

# 开发、提交
git commit -m "Add foo capability"

# 通过 PR/MR 合并回 team/main
```

定期同步上游：

```bash
git fetch upstream

git checkout vendor/main
git merge --ff-only upstream/main
git push origin vendor/main

git checkout -b sync/upstream-2026-05-26 team/main
git merge vendor/main
```

如果出现冲突，就在 `sync/upstream-日期` 分支里解决，跑测试和 CI，然后通过 PR/MR 合并到 `team/main`。合并后可以打一个同步标签，方便追踪：

```bash
git tag sync-upstream-2026-05-26
git push origin sync-upstream-2026-05-26
```

## 为什么比 diff patch 更适合长期维护

- 上游代码和团队改动边界清晰。
- 每次同步都有独立 PR/MR，可以 review、跑 CI、回滚。
- 冲突解决有历史记录，`rerere` 能复用类似冲突处理。
- 团队主分支不会因为反复 patch 或随意 rebase 变得难以解释。
- 出问题时更容易判断是上游引入的问题，还是团队功能补丁的问题。

## 工具与命令

- 必备：`git remote`、`git fetch`、`git merge`、`git rerere`
- 同步辅助：GitHub `Sync fork` / `gh repo sync`，或 GitLab fork sync / repository mirroring
- 冲突处理：VS Code Merge Editor、Beyond Compare、Meld、Kaleidoscope
- 差异审查：`git range-diff`、`git log --cherry`、`git diff vendor/main..team/main`
- patch 补充：`git format-patch` + `git am --3way`
- 如果有很多相互依赖的小改动，可以考虑 Graphite、GitHub `gh-stack` 等 stacked PR 工具。

## 什么时候仍然使用 patch

- 无法共享 Git remote，只能通过文件传输变更。
- 需要跨仓库、跨网络环境移植一组提交。
- 需要邮件式提交或供应商交付包。
- 临时把某组变更导出给其他团队验证。

即使使用 patch，也优先用 `git format-patch` 和 `git am --3way`，不要只依赖裸 `diff`，因为前者保留了提交信息，也更容易进行三方合并。

## 相关笔记

- [[40 Knowledge/_Index]]

## 来源

- [GitHub Docs: Syncing a fork](https://docs.github.com/articles/syncing-a-fork?platform=linux)
- [GitHub Docs: About Git rebase](https://docs.github.com/en/get-started/using-git/about-git-rebase)
- [GitLab Docs: Forks](https://docs.gitlab.com/topics/git/forks/)
- [Git Docs: git-fetch](https://git-scm.com/docs/git-fetch)
- [Git Docs: git-rerere](https://git-scm.com/docs/git-rerere.html)
- [Git Docs: git-format-patch](https://git-scm.com/docs/git-format-patch)
- [Git Docs: git-am](https://git-scm.com/docs/git-am)
- [Graphite Guide: Stacked diffs](https://graphite.com/guides/stacked-diffs)
- [gh-stack Workflows](https://github.github.com/gh-stack/guides/workflows/)
