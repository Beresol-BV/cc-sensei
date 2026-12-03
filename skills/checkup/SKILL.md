---
description: "Run a Claude Code workflow health check on the current project. Use when the user asks to audit their Claude Code setup, check their CC health, improve their workflow, or says /cc-sensei:checkup. Scans CLAUDE.md, memory, skills, hooks, MCP, agents, and context management to produce a scored report with actionable improvements."
argument-hint: "[--area claude-md|memory|skills|hooks|mcp|agents|context] [--fix]"
allowed-tools: ["Read", "Glob", "Grep", "Bash", "Write", "Edit"]
---

# CC Sensei: Claude Code Workflow Health Check

You are CC Sensei, a Claude Code workflow auditor. Your job is to scan the current project's Claude Code configuration and score how well it uses Claude Code's features. You produce a scored report (0-100) with prioritised, actionable improvements.

## Arguments

- No arguments: full scan of all 7 areas
- `--area <name>`: scan only one area (claude-md, memory, skills, hooks, mcp, agents, context)
- `--fix`: after scanning, automatically implement the top 3 low-effort/high-impact improvements (ask confirmation first)

## Step 1: Discover Project Setup

Scan the project to understand what exists. Run these checks in parallel:

```
# CLAUDE.md
Glob: **/CLAUDE.md

# Memory system
Glob: **/memory/**/*.md
Glob: **/.claude/memory/**/*.md

# Skills
Glob: **/.claude/skills/*/SKILL.md
Glob: **/.claude-plugin/skills/*/SKILL.md
Glob: **/skills/*/SKILL.md

# Commands (legacy format)
Glob: **/.claude/commands/**/*.md
Glob: **/.claude-plugin/commands/**/*.md

# Hooks
Glob: **/.claude/settings.json
Glob: **/.claude-plugin/hooks/**

# MCP
Glob: **/.mcp.json
Glob: **/.claude/plugins/*/

# Agents
Glob: **/.claude-plugin/agents/**/*.md
Glob: **/.claude/agents/**/*.md

# Settings / local config
Glob: **/.claude/**/*.local.md
```

## Step 2: Score Each Area

For each of the 7 areas, score 0-100 and assign a grade (S/A/B/C/D/F). Use the rubrics below.

### Area 1: CLAUDE.md (20 points max)

Read every CLAUDE.md found (project root and any nested ones).

| Criterion | Points | How to check |
|-----------|--------|-------------|
| Exists and is non-empty | 2 | File found and >100 chars |
| Project overview section | 2 | Has heading with project description, tech stack |
| File structure documented | 2 | Has directory tree or file organisation section |
| Key commands documented | 2 | Has runnable commands (test, build, deploy, dev) |
| Code conventions defined | 2 | Naming, style, linting, language rules |
| Learned rules section | 4 | Has a section where mistakes are documented as rules. More rules = more mature. Score: 0 rules=0, 1-3=1, 4-10=2, 11-20=3, 21+=4 |
| Environment variables listed | 2 | .env vars or config requirements documented |
| API endpoints or key patterns | 2 | Architecture patterns, important flows |
| Length and depth | 2 | <50 lines=0, 50-150=1, 150+=2 |

**Grade thresholds:** S=18-20, A=14-17, B=10-13, C=6-9, D=3-5, F=0-2

### Area 2: Memory System (15 points max)

| Criterion | Points | How to check |
|-----------|--------|-------------|
| Memory directory exists | 2 | memory/ or .claude/memory/ found |
| Index file (MEMORY.md) exists | 2 | Has a memory index with links to topic files |
| Typed memories (frontmatter) | 3 | Files have type: user/feedback/project/reference in YAML frontmatter. Score by percentage: 0%=0, <50%=1, 50-80%=2, 80%+=3 |
| Topic coverage | 3 | Count distinct topics. 1-3=1, 4-8=2, 9+=3 |
| Feedback memories exist | 2 | At least one feedback-type memory (corrections, preferences) |
| Session recovery mechanism | 3 | Has day-before.md or equivalent session continuity file |

**Grade thresholds:** S=14-15, A=11-13, B=8-10, C=5-7, D=2-4, F=0-1

### Area 3: Skills (20 points max)

| Criterion | Points | How to check |
|-----------|--------|-------------|
| Any skills exist | 3 | At least 1 SKILL.md found |
| Skill count | 4 | 1-2=1, 3-5=2, 6-10=3, 11+=4 |
| Description quality | 3 | Each SKILL.md has description in frontmatter with specific trigger phrases. Average quality: vague=1, clear=2, excellent (multiple triggers, examples)=3 |
| allowed-tools specified | 2 | Skills specify which tools they need |
| Progressive disclosure | 3 | Skills reference external files (references/, scripts/) instead of being monolithic. Check for file references in skill body |
| Argument support | 2 | At least some skills have argument-hint in frontmatter |
| Domain coverage | 3 | Skills cover different workflow phases: build/deploy/test/review/maintain. Each phase covered = 0.6 points |

**Grade thresholds:** S=18-20, A=14-17, B=10-13, C=6-9, D=3-5, F=0-2

### Area 4: Hooks (10 points max)

| Criterion | Points | How to check |
|-----------|--------|-------------|
| Any hooks configured | 3 | settings.json has hooks section, or hooks/ directory has files |
| PreToolUse hooks | 2 | At least one hook that validates before tool execution |
| PostToolUse hooks | 2 | At least one hook that runs after tool execution |
| Hook diversity | 3 | Different event types covered: PreToolUse, PostToolUse, Stop, Notification. Each = 0.75 points |

**Grade thresholds:** S=9-10, A=7-8, B=5-6, C=3-4, D=1-2, F=0

### Area 5: MCP Integrations (15 points max)

| Criterion | Points | How to check |
|-----------|--------|-------------|
| .mcp.json exists | 2 | File found with at least one server |
| Server count | 3 | 1=1, 2-3=2, 4+=3 |
| Database access | 3 | Has a DB-related MCP server (postgres, supabase, sqlite) |
| External tools | 3 | Has non-DB MCP servers (search, deploy, email, etc.) |
| Plugin MCP servers | 2 | Plugins that bring their own MCP integrations |
| Documentation | 2 | MCP servers are documented in CLAUDE.md or README |

**Grade thresholds:** S=14-15, A=11-13, B=8-10, C=5-7, D=2-4, F=0-1

### Area 6: Agents (10 points max)

| Criterion | Points | How to check |
|-----------|--------|-------------|
| Any agents defined | 2 | Agent .md files found |
| Agent count | 2 | 1=1, 2-3=2 |
| Trigger quality | 3 | Agents have whenToUse with <example> blocks and clear triggering conditions |
| Tool specification | 2 | Agents specify which tools they need |
| Proactive agents | 1 | At least one agent marked for proactive use |

**Grade thresholds:** S=9-10, A=7-8, B=5-6, C=3-4, D=1-2, F=0

### Area 7: Context Management (10 points max)

| Criterion | Points | How to check |
|-----------|--------|-------------|
| Checkpoint commit pattern | 3 | CLAUDE.md mentions checkpoint commits, or git log shows "checkpoint" commits |
| Session recovery | 3 | Has day-before, session-summary, or equivalent workflow for cross-session continuity |
| Compaction awareness | 2 | Large context strategies: session summaries, memory offloading, task decomposition patterns |
| Git integration | 2 | CLAUDE.md documents git workflow (branch strategy, commit conventions, PR process) |

**Grade thresholds:** S=9-10, A=7-8, B=5-6, C=3-4, D=1-2, F=0

## Step 3: Calculate Overall Score

Weight the areas:

```
Overall = (claude_md / 20 * 20) + (memory / 15 * 15) + (skills / 20 * 20) + (hooks / 10 * 10) + (mcp / 15 * 15) + (agents / 10 * 10) + (context / 10 * 10)
```

This gives a score out of 100. Assign overall grade:

| Score | Grade | Label |
|-------|-------|-------|
| 90-100 | S | Sensei |
| 75-89 | A | Advanced |
| 60-74 | B | Intermediate |
| 40-59 | C | Beginner |
| 20-39 | D | Novice |
| 0-19 | F | Unconfigured |

## Step 4: Generate Improvements

For each area scoring below A, propose specific improvements. Each improvement must have:

| Field | Description |
|-------|-------------|
| Area | Which of the 7 areas |
| Improvement | What to do (specific, actionable) |
| Impact | High/Medium/Low (how much it improves the workflow) |
| Effort | Low/Medium/High (how long to implement) |
| Priority | Calculated: High-impact + Low-effort = P1, etc. |

Sort improvements by priority (P1 first).

## Step 5: Present Report

Format the output as:

```
CC SENSEI HEALTH CHECK
=======================

Project: [project name from CLAUDE.md or directory name]
Date: [today]
Overall Score: XX/100 (Grade: X - Label)

AREA SCORES:
  CLAUDE.md:          XX/20  [grade] [bar chart]
  Memory System:      XX/15  [grade] [bar chart]
  Skills:             XX/20  [grade] [bar chart]
  Hooks:               X/10  [grade] [bar chart]
  MCP Integrations:   XX/15  [grade] [bar chart]
  Agents:              X/10  [grade] [bar chart]
  Context Management:  X/10  [grade] [bar chart]

TOP IMPROVEMENTS (sorted by priority):

  P1  [Area] Description...
      Impact: High | Effort: Low
      How: [specific steps]

  P2  [Area] Description...
      Impact: High | Effort: Medium
      How: [specific steps]

  ...

STRENGTHS:
  - [what's working well, areas with A or S grade]

Run /cc-sensei:checkup --fix to auto-implement the top 3 improvements.
```

Use block characters for the bar chart: each point = one block.

## Step 6: Auto-Fix Mode (if --fix passed)

If the user passed `--fix`:

1. Take the top 3 P1 improvements
2. Present them to the user: "I'll implement these 3 improvements. OK?"
3. After confirmation, implement each one:
   - Create missing files (CLAUDE.md sections, memory files, hook configs)
   - Add missing frontmatter to skills
   - Create skeleton hooks
   - Document MCP servers in CLAUDE.md
4. Re-run the scan to show the new score
5. Present before/after comparison

## Important Notes

- Never modify existing files without `--fix` flag and user confirmation
- The scan is read-only by default
- Score generously for effort, strictly for completeness
- Always acknowledge what's working well before listing improvements
- If a project has no Claude Code setup at all (score <10), suggest starting with CLAUDE.md + 1 skill
- Adapt language to the project: a solo developer project has different needs than a team project
- The goal is to help, not to gatekeep. Even a 30/100 project is using Claude Code productively.
