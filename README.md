# CC Sensei

Claude Code workflow health check. Scans your project's Claude Code configuration and scores how well you use its features, then proposes actionable improvements.

## What it checks

| Area | Weight | What it scans |
|------|--------|---------------|
| CLAUDE.md | 20% | Project context, learned rules, conventions, commands |
| Memory System | 15% | Typed memories, index, session recovery, feedback loop |
| Skills | 20% | Count, description quality, progressive disclosure, domain coverage |
| Hooks | 10% | Event automation, pre/post tool validation |
| MCP Integrations | 15% | Database access, external tools, documentation |
| Agents | 10% | Autonomous tasks, trigger quality, proactive use |
| Context Management | 10% | Checkpoint commits, session recovery, compaction |

## Grading

| Score | Grade | Label |
|-------|-------|-------|
| 90-100 | S | Sensei |
| 75-89 | A | Advanced |
| 60-74 | B | Intermediate |
| 40-59 | C | Beginner |
| 20-39 | D | Novice |
| 0-19 | F | Unconfigured |

## Usage

```bash
# Full health check
/cc-sensei:checkup

# Scan a specific area
/cc-sensei:checkup --area skills

# Scan and auto-fix top 3 improvements
/cc-sensei:checkup --fix
```

## Installation

Add to your project's `.claude/settings.json`:

```json
{
  "plugins": [
    "/path/to/cc-sensei"
  ]
}
```

Or run Claude Code with:

```bash
claude --plugin-dir /path/to/cc-sensei
```

## Author

Victor Sole (Beresol) -- Built with Claude Code for Claude Code users.
