# /recap - Fresh Start Context

Get caught up at the start of a new session.

## Usage

```
/recap
```

## What It Does

1. Read current focus
2. Check recent retrospectives
3. Show pending tasks
4. Summarize context

## Output

```markdown
## 🔄 Session Recap

### Current Focus
[from ψ/inbox/focus.md]

### Recent Activity
[from last retrospective]

### Pending Tasks
[from WIP.md or issues]

### Quick Context
[key things to remember]
```

## Tiered Loading

| Tier | What | When |
|------|------|------|
| 1 | focus.md | Always |
| 2 | Last retrospective | If relevant |
| 3 | WIP.md | If exists |
| 4 | Recent learnings | If asked |
