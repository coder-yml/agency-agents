# Trae 集成

将完整的 Agency 角色库安装为 [Trae](https://www.trae.ai) skills。每个 agent 都会添加 `agency-` 前缀，以避免与你自己的 skills 冲突。

## 安装

```bash
./scripts/install.sh --tool trae
```

这会将 `integrations/trae/` 中的文件复制到 `~/.trae/skills/`（用户级）。Trae CN 的用户 skills 位于 `~/.trae-cn/skills/`；当 `~/.trae-cn` 存在且 `~/.trae` 不存在时，安装器会使用该目录。

对于项目范围内的 skills，在项目根目录运行安装器，并使用本仓库副本的完整路径：

```bash
TRAE_SKILLS_DIR=.trae/skills /path/to/agency-agents/scripts/install.sh --tool trae
```

Trae 只从你信任的文件夹加载项目 skills。如果它们没有出现，请检查项目是否处于 Restricted Mode。在不受信任的项目中，这些副本还会遮蔽同名的用户级 skills。

`TRAE_SKILLS_DIR` 会覆盖默认目标目录，`--path` 会同时覆盖两者。

要安装更少的 skills，可以选择分部：

```bash
./scripts/install.sh --tool trae --division engineering
```

这不会移除你已经安装的 skills。

## 使用 Skill

Trae 从下面的目录加载 skills。在聊天中输入 `/` 并选择一个：

```
/agency-frontend-developer Review this component.
```

可用的 slug 遵循 `agency-<agent-name>` 模式，例如：
- `agency-frontend-developer`
- `agency-backend-architect`
- `agency-reality-checker`
- `agency-growth-hacker`

## 重新生成

在修改 agents 之后，重新生成 skill 文件：

```bash
./scripts/convert.sh --tool trae
```

## 文件格式

每个 skill 都是一个包含 `SKILL.md` 的目录，带有标准 Agent-Skills frontmatter（`name` 和 `description`），正文为 agent 人格：

```markdown
---
name: 'agency-frontend-developer'
description: 'Expert frontend developer specializing in modern web technologies, React/Vue/Angular frameworks, UI implementation, and performance optimization'
---
...agent body...
```

这与 Antigravity、Osaurus 和 DeepSeek Harness 的 skill 输出逐字节相同（`skill-md` 格式）。

## Trae 读取的 Skill 目录

| 范围 | Trae | Trae CN |
|---|---|---|
| 项目 | `<project>/.trae/skills` | `<project>/.trae/skills` |
| 用户 | `~/.trae/skills` | `~/.trae-cn/skills` |
