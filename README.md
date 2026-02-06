# tech-lead skill for Claude Code

A Claude Code skill that acts as a Technical Lead for software development projects.

## Features

- Requirements analysis and task breakdown
- Architectural design and technical solution planning
- Coordinates both **development agents** (Cursor, Kiro, Trae) and **design tools** (Figma, Google Stitch)
- Code review and design output validation
- Progress reporting and documentation

## Installation

1. Copy this directory to `~/.claude/skills/tech-lead/`
2. Restart Claude Code
3. Use `/tech-lead` to activate the skill

## Usage

```
/tech-lead
```

The skill will guide you through:
1. Requirements gathering
2. Task breakdown
3. UI/UX design coordination (if needed)
4. Development agent assignment
5. Code/design review
6. Completion reporting

## Workflow

For tasks requiring UI design, the skill will:
1. Ask if you want to use professional design tools
2. **If yes**: Generate a UI Design Requirements Document for you to execute in Figma/Google Stitch
3. **If no**: Handle UI design internally with simple, functional approach

## Files

- `skill.md` - Main skill definition
- `references/task-template.md` - Task assignment template

## License

MIT
