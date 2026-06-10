# redskill-template - thin GitHub skill pointer
Markdown

<directory>
No subdirectories. The template is intentionally flat.
</directory>

<config>
SKILL.md - reusable thin redskill template; points to one GitHub repo and declares install/clone recovery.
README.md - human guide; explains how to copy the template and replace placeholders.
AGENTS.md - architecture mirror; records the template's file roles and update law.
</config>

Architecture decisions:
SKILL.md is the whole redskill. The only source coordinate is a GitHub URL. Missing resources are repaired by `npx skills add <owner>/<repo>` or `git clone`, never by memory reconstruction.

Change log:
2026-06-10 - Created the minimal redskill template with adapter, contract, and architecture map.
2026-06-10 - Removed source-platform mapping; reduced source identity to one GitHub URL.
2026-06-10 - Removed REDSKILL.md; collapsed redskill into one generic SKILL.md pointer.
2026-06-10 - Removed GEB header from generated redskill template; final skill stays platform-neutral.
2026-06-10 - Added README.md as the human-facing guide for copying the redskill template.

[PROTOCOL]: 变更时更新此头部，然后检查 AGENTS.md
