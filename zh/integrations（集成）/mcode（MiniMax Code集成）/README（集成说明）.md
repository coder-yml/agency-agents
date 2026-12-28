# MiniMax Code 集成

[MiniMax Code](https://code.minimax.io)（`mcode`）会发现 Agent-Skills 的 `SKILL.md` 文件。每个 agency agent 都会加上 `agency-` 前缀，并安装为可通过 `/agency-<slug>` 使用的 skill。

生成的文件来自 `scripts/convert.sh --tool mcode`，它会为每个 agency agent 向 `integrations/mcode/` 写入一个 `agency-<slug>/SKILL.md`。这些生成文件不会被提交（见 `.gitignore`）；请在本地重新生成。

## 生成

在仓库根目录：

```bash
./scripts/convert.sh --tool mcode
```

## 安装

用户级安装到 `${MINIMAX_DATA_DIR:-~/.minimax}/skills/`：

```bash
./scripts/install.sh --tool mcode
```

如果你为 MiniMax Code 设置了 `MINIMAX_DATA_DIR`，安装器也需要设置同样的值。Skills 会放入该目录下的 `skills/` 文件夹。当 `MINIMAX_DATA_DIR` 未设置时，会使用 `MAVIS_DATA_DIR`。名为 `work` 的配置档请使用 `MINIMAX_DATA_DIR=~/.minimax-work`。

如果较旧的 `~/.mavis` 文件夹仍保存着你的数据，且 `~/.minimax` 为空，安装器会停止。请先打开一次 MiniMax Code 桌面应用，让它迁移数据，然后再安装。如果你只用命令行，加上 `--path ~/.minimax/skills`。这会跳过该检查；如果你确实需要旧会话，请先确认应用已经迁移它们。

对此工具，`--link` 会复制文件，因为 MiniMax Code 不会加载链接的 skill 文件。更新 agents 之后，运行 `./scripts/convert.sh --tool mcode` 并再次安装。

要安装到项目中，使用 `--path`：

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool mcode --path .minimax/skills
```

## 安装更少的 agents

MiniMax Code 会把每个已启用 skill 的名称提供给模型，但会限制 description 所占篇幅。安装完整花名册后，大多数 agents 只会按名称列出。你自己的 skills 以及 MiniMax Code 的内置 skills 也可能失去 description，第一周尤其明显。模型自行选择 skill 时，可依据的信息就会更少。只安装你使用的分部可以避免大部分这种情况：

```bash
./scripts/install.sh --tool mcode --division engineering
```

这不会移除你已经安装的 skills。

## 激活

输入 `/` 和 agent 名称。`/skills` 会列出全部 skills，并允许你逐个开启或关闭：

```
/agency-frontend-developer review this React component
```
