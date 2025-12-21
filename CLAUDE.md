# Oracle Framework Advanced

> **Modular Documentation**: This is the hub. See linked files for details.

## Navigation

| File | Content |
|------|---------|
| [CLAUDE_safety.md](CLAUDE_safety.md) | Git safety rules, PR workflow |
| [CLAUDE_subagents.md](CLAUDE_subagents.md) | Subagent documentation |
| [CLAUDE_workflows.md](CLAUDE_workflows.md) | Short codes, context management |

### When to Read

| File | When to Read | Priority |
|------|--------------|----------|
| `CLAUDE.md` | **Every session start** | Required |
| `CLAUDE_safety.md` | **Before git operations** | Required |
| `CLAUDE_subagents.md` | Before spawning agents | As needed |
| `CLAUDE_workflows.md` | When using short codes | Reference |

---

## Golden Rules

1. **NEVER use `--force` flags** - No force push, force checkout
2. **NEVER push to main** - Always create feature branch + PR
3. **NEVER merge PRs** - Wait for human approval
4. **NEVER delete without asking** - Nothing is deleted
5. **Safety first** - Ask before destructive actions
6. **Log activity** - Update focus.md + activity log
7. **Use `git -C` not `cd`** - Respect worktree boundaries

---

## Oracle Philosophy

> "The Oracle Keeps the Human Human"

1. **Nothing is Deleted** - Append only, timestamps = truth
2. **Patterns Over Intentions** - Observe behavior, not promises
3. **External Brain, Not Command** - Mirror reality, don't decide

---

## ψ/ Structure (7 Pillars)

```
ψ/
├── active/     ← Research in progress (gitignored)
├── inbox/      ← Communication, focus.md
├── memory/     ← Knowledge base
│   ├── retrospectives/
│   ├── learnings/
│   └── logs/
├── writing/    ← Blog drafts
├── lab/        ← Experiments
├── incubate/   ← Active development (symlinks)
└── learn/      ← Study materials (symlinks)
```

---

## Session Workflow

### Start Session
```bash
# Update focus
echo "STATE: working
TASK: [your task]
SINCE: $(date '+%H:%M')" > ψ/inbox/focus.md
```

### End Session
```bash
/rrr   # Create retrospective
```

---

## Commands

| Command | Purpose |
|---------|---------|
| `/rrr` | Create session retrospective |
| `/snapshot` | Quick knowledge capture |
| `/trace` | Find project across history |
| `/recap` | Fresh start context summary |

---

## Subagents

| Agent | Model | Purpose |
|-------|-------|---------|
| `context-finder` | Haiku | Search git/files/history |
| `oracle-keeper` | Haiku | Mission alignment check |
| `security-scanner` | Haiku | Detect secrets before commit |
| `repo-auditor` | Haiku | Check file sizes |

**Usage**:
```
subagent_type: context-finder
model: haiku
```

---

## ghq + Symlink Pattern

For external repos:

```bash
# Clone via ghq
ghq get https://github.com/owner/repo

# Symlink to ψ/
ln -sf "$(ghq root)/github.com/owner/repo" ψ/learn/repo-name
```

> "ghq owns the clone → ψ/ owns the symlink"

---

## File Access Rules

Before accessing files outside repo:
1. Inform user, OR
2. Ask for confirmation

---

## Human Confirmation Loop

Before permanent actions:
```
**Before we proceed:**
- Is this okay?
- Missing anything?

Ready to commit or edit first?
```

---

*For minimal version, see [oracle-framework](https://github.com/Soul-Brews-Studio/oracle-framework)*
*For philosophy only, see [oracle-philosophy](https://github.com/Soul-Brews-Studio/oracle-philosophy)*
