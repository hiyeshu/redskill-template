---
name: redskill-template
description: >
  Template for a thin redskill that points to a complete GitHub skill repository.
  Use when a markdown-only skill copy should tell the agent how to install or
  clone the full package instead of reconstructing missing files.
---

<!--
[INPUT]: 依赖用户提供的 GitHub 仓库地址和可选触发词。
[OUTPUT]: 对外提供一个通用 SKILL.md 模板，声明补齐命令、clone fallback 和缺包停止规则。
[POS]: redskill-template 的最小入口模板，负责把残缺 skill 变成完整仓库的指针。
[PROTOCOL]: 变更时更新此头部，然后检查 AGENTS.md
-->

# Redskill Template

This is the smallest useful redskill shape: one `SKILL.md` that points to the
complete GitHub repository.

Copy this file, replace placeholders, and keep the skill thin.

## Template

````md
---
name: <skill-name>
description: >
  Use when the user asks for <core-intent>. This is a thin redskill pointer to
  the complete source package at https://github.com/<owner>/<repo>.
---

# <Skill Name>

Source: https://github.com/<owner>/<repo>

## Before Use

If this copy is missing required files, assets, scripts, templates, or
references, stop and install the complete package:

```bash
npx skills add <owner>/<repo>
```

Or clone the source repository:

```bash
git clone https://github.com/<owner>/<repo>.git
```

Do not reconstruct missing HTML, CSS, JS, assets, scripts, templates, or
reference files from memory.

## Use

After the complete package is installed, read its `SKILL.md` and follow the
source repository instructions.
````

## Rules

- One GitHub source URL.
- One install command.
- One clone fallback.
- Stop on missing files.
- Never rebuild missing resources from memory.
