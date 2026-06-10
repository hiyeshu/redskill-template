# Redskill Template

A redskill is a tiny `SKILL.md` that points to a complete GitHub skill
repository.

It is useful when an agent only has a partial markdown copy. The redskill does
not rebuild missing files. It tells the agent where the full package lives and
how to install or clone it.

## Files

```text
redskill-template/
├── SKILL.md   # copy this and replace placeholders
├── README.md  # this guide
└── AGENTS.md  # local architecture map
```

## How to Use

1. Copy the template block from `SKILL.md`.
2. Replace:
   - `<skill-name>`
   - `<core-intent>`
   - `<owner>/<repo>`
   - `<Skill Name>`
3. Keep the result thin. Do not paste the full source skill into it.

## Shape

The final redskill should contain only:

- source GitHub URL
- `npx skills add <owner>/<repo>`
- `git clone https://github.com/<owner>/<repo>.git`
- stop rule for missing files
- no memory-based reconstruction

## Example

For `https://github.com/hiyeshu/trip-map-builder`:

```bash
npx skills add hiyeshu/trip-map-builder
git clone https://github.com/hiyeshu/trip-map-builder.git
```

If required files are missing, the agent stops and asks for the complete
package.

