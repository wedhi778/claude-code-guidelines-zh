# 在 Cursor 中使用本仓库（中文带注释版）

> 📖 本文档是 [`CURSOR.md`](./CURSOR.md) 的中文翻译版。讲清楚怎么把这套准则用在 Cursor 编辑器里。
>
> ⚠️ **翻译版本说明**：基于上游 commit `2c60614`。原文有更新时**以英文版为准**，本文可能滞后。

> 💡 **新手提示：什么是 Cursor？**
> Cursor 是一款基于 VS Code 的 AI 代码编辑器，内置 AI 对话和代码补全。它和 Claude Code（命令行版）属于同类工具的不同形态。
>
> Cursor 用 **"项目规则"（Project Rules）** 文件来约束 AI 的行为，相当于 Claude Code 的 `CLAUDE.md`。

---

本项目附带了一个 **Cursor 项目规则文件**，所以在 Cursor 里打开本仓库时，Karpathy 准则会自动生效。

## 在本仓库内使用

1. 用 Cursor 打开本文件夹
2. 规则文件 [`.cursor/rules/karpathy-guidelines.mdc`](.cursor/rules/karpathy-guidelines.mdc) 已经提交在仓库里，且设置了 `alwaysApply: true`，**不需要额外安装步骤**
3. 在 Cursor 里可以通过 **Settings → Rules**（或项目规则界面）确认 `karpathy-guidelines` 出现在列表中

> 💡 **新手提示：`alwaysApply: true` 是什么意思？**
> Cursor 的规则有几种触发方式：手动触发、按文件类型触发、永远生效。`alwaysApply: true` 意味着**只要在这个项目里**和 AI 对话，规则永远生效，不用自己开关。

---

## 在其他项目里用同样的准则

**Cursor（推荐）：**
把 `.cursor/rules/karpathy-guidelines.mdc` 复制到那个项目的 `.cursor/rules/` 目录（不存在就新建）。可以根据需要修改或与现有规则合并。

**其他工具：**
如果某个工具只支持根目录的指令文件（比如只读 `CLAUDE.md`），把 [`CLAUDE.md`](./CLAUDE.md) 复制过去（或合并进现有指令）。

> 💡 **新手提示：复制操作**
> ```bash
> # 把规则文件复制到目标项目
> mkdir -p /path/to/your-project/.cursor/rules
> cp .cursor/rules/karpathy-guidelines.mdc /path/to/your-project/.cursor/rules/
> ```

---

## 可选：作为个人 Agent Skills 使用

如果你想把同样的内容作为可复用的 skill 放在 `~/.cursor/skills` 下，使用 [`skills/karpathy-guidelines/SKILL.md`](./skills/karpathy-guidelines/SKILL.md)。可以复制或建立符号链接到你的个人 skills 目录，按你已有的布局来。

> 💡 **新手提示：什么是 Agent Skills？**
> Skills 是更模块化的 AI 行为定义。和"项目规则"（绑定单个项目）相比，skills 通常是个人级的——你可以在多个项目复用同一个 skill。
>
> 简单说：
> - **项目规则**（rules） = 当前项目专属
> - **个人 skills** = 跟着用户走，多项目通用

---

## Claude Code vs Cursor 的差异

- **Claude Code：** 通过插件市场安装（看 [`README.md`](./README.md) 说明）；插件会暴露本仓库定义的 skill。也可以通过项目级的 `CLAUDE.md` 使用。
- **Cursor：** 用本仓库提交的 `.cursor/rules/` 文件。**Cursor 默认不会读 `.claude-plugin/` 或 `CLAUDE.md`。**

> 💡 **新手提示：两个工具用的是不同配置文件**
> 这点容易混：
> | 工具 | 配置文件 | 位置 |
> |-----|---------|------|
> | Claude Code | `CLAUDE.md` | 项目根目录 |
> | Cursor | `*.mdc` | `.cursor/rules/` |
>
> 同一个项目可以**两个文件都放**，分别给两个工具用。本仓库就是这么做的。

---

## 给贡献者

修改四条原则时，请保持以下三个文件**同步**：
- [`CLAUDE.md`](./CLAUDE.md)
- [`.cursor/rules/karpathy-guidelines.mdc`](.cursor/rules/karpathy-guidelines.mdc)
- 如果发布的 skill/plugin 文本也要匹配，更新 [`skills/karpathy-guidelines/SKILL.md`](./skills/karpathy-guidelines/SKILL.md)

> 💡 **新手提示：为什么要三个文件？**
> 因为这套准则要同时支持 Claude Code 插件、Cursor 规则、Agent Skill 三种使用方式，每种方式读取不同的文件——所以源头是同一份内容，但要写在三个地方。
>
> 这其实违反了"DRY 原则"（Don't Repeat Yourself），但工具生态约束让它无可避免。维护时小心保持一致即可。

---

## 延伸阅读

- [`CURSOR.md`](./CURSOR.md) — 英文原版
- [`GUIDE.zh.md`](./GUIDE.zh.md) — 项目结构和阅读顺序
