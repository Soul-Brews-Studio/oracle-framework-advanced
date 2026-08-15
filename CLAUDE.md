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

## Commands (Top 10)

| Command | Purpose |
|---------|---------|
| `/rrr` | Create session retrospective |
| `/snapshot` | Quick knowledge capture |
| `/recap` | Fresh start context |
| `/trace` | Find project across history |
| `/feel` | Log emotions |
| `/fyi` | Log information |
| `/idea` | Log ideas for later |
| `/pending` | Show pending tasks |
| `/wip` | Show work in progress |
| `/jump` | Switch topics (with stack) |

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

<!-- rtk-instructions v2 -->
# RTK (Rust Token Killer) - Token-Optimized Commands

## Golden Rule

**Always prefix commands with `rtk`**. If RTK has a dedicated filter, it uses it. If not, it passes through unchanged. This means RTK is always safe to use.

**Important**: Even in command chains with `&&`, use `rtk`:
```bash
# ❌ Wrong
git add . && git commit -m "msg" && git push

# ✅ Correct
rtk git add . && rtk git commit -m "msg" && rtk git push
```

## RTK Commands by Workflow

### Build & Compile (80-90% savings)
```bash
rtk cargo build         # Cargo build output
rtk cargo check         # Cargo check output
rtk cargo clippy        # Clippy warnings grouped by file (80%)
rtk tsc                 # TypeScript errors grouped by file/code (83%)
rtk lint                # ESLint/Biome violations grouped (84%)
rtk prettier --check    # Files needing format only (70%)
rtk next build          # Next.js build with route metrics (87%)
```

### Test (60-99% savings)
```bash
rtk cargo test          # Cargo test failures only (90%)
rtk go test             # Go test failures only (90%)
rtk jest                # Jest failures only (99.5%)
rtk vitest              # Vitest failures only (99.5%)
rtk playwright test     # Playwright failures only (94%)
rtk pytest              # Python test failures only (90%)
rtk rake test           # Ruby test failures only (90%)
rtk rspec               # RSpec test failures only (60%)
rtk test <cmd>          # Generic test wrapper - failures only
```

### Git (59-80% savings)
```bash
rtk git status          # Compact status
rtk git log             # Compact log (works with all git flags)
rtk git diff            # Compact diff (80%)
rtk git show            # Compact show (80%)
rtk git add             # Ultra-compact confirmations (59%)
rtk git commit          # Ultra-compact confirmations (59%)
rtk git push            # Ultra-compact confirmations
rtk git pull            # Ultra-compact confirmations
rtk git branch          # Compact branch list
rtk git fetch           # Compact fetch
rtk git stash           # Compact stash
rtk git worktree        # Compact worktree
```

Note: Git passthrough works for ALL subcommands, even those not explicitly listed.

### GitHub (26-87% savings)
```bash
rtk gh pr view <num>    # Compact PR view (87%)
rtk gh pr checks        # Compact PR checks (79%)
rtk gh run list         # Compact workflow runs (82%)
rtk gh issue list       # Compact issue list (80%)
rtk gh api              # Compact API responses (26%)
```

### JavaScript/TypeScript Tooling (70-90% savings)
```bash
rtk pnpm list           # Compact dependency tree (70%)
rtk pnpm outdated       # Compact outdated packages (80%)
rtk pnpm install        # Compact install output (90%)
rtk npm run <script>    # Compact npm script output
rtk npx <cmd>           # Compact npx command output
rtk prisma              # Prisma without ASCII art (88%)
```

### Files & Search (60-75% savings)
```bash
rtk ls <path>           # Tree format, compact (65%)
rtk read <file>         # Code reading with filtering (60%)
rtk grep <pattern>      # Search grouped by file (75%)
rtk find <pattern>      # Find grouped by directory (70%)
```

### Analysis & Debug (70-90% savings)
```bash
rtk err <cmd>           # Filter errors only from any command
rtk log <file>          # Deduplicated logs with counts
rtk json <file>         # JSON structure without values
rtk deps                # Dependency overview
rtk env                 # Environment variables compact
rtk summary <cmd>       # Smart summary of command output
rtk diff                # Ultra-compact diffs
```

### Infrastructure (85% savings)
```bash
rtk docker ps           # Compact container list
rtk docker images       # Compact image list
rtk docker logs <c>     # Deduplicated logs
rtk kubectl get         # Compact resource list
rtk kubectl logs        # Deduplicated pod logs
```

### Network (65-70% savings)
```bash
rtk curl <url>          # Compact HTTP responses (70%)
rtk wget <url>          # Compact download output (65%)
```

### Meta Commands
```bash
rtk gain                # View token savings statistics
rtk gain --history      # View command history with savings
rtk discover            # Analyze Claude Code sessions for missed RTK usage
rtk proxy <cmd>         # Run command without filtering (for debugging)
rtk init                # Add RTK instructions to CLAUDE.md
rtk init --global       # Add RTK to ~/.claude/CLAUDE.md
```

## Token Savings Overview

| Category | Commands | Typical Savings |
|----------|----------|-----------------|
| Tests | vitest, playwright, cargo test | 90-99% |
| Build | next, tsc, lint, prettier | 70-87% |
| Git | status, log, diff, add, commit | 59-80% |
| GitHub | gh pr, gh run, gh issue | 26-87% |
| Package Managers | pnpm, npm, npx | 70-90% |
| Files | ls, read, grep, find | 60-75% |
| Infrastructure | docker, kubectl | 85% |
| Network | curl, wget | 65-70% |

Overall average: **60-90% token reduction** on common development operations.
<!-- /rtk-instructions -->