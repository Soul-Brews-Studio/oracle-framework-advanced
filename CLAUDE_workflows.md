# Workflows & Short Codes

## Session Workflow

### Start Session

```bash
# 1. Check what's pending
cat ψ/inbox/focus.md

# 2. Update focus
echo "STATE: working
TASK: [description]
SINCE: $(date '+%H:%M')" > ψ/inbox/focus.md

# 3. Log activity
echo "$(date '+%Y-%m-%d %H:%M') | working | [task]" >> ψ/memory/logs/activity.log
```

### End Session

```bash
# Create retrospective
/rrr

# Update focus
echo "STATE: completed
TASK: [description]" > ψ/inbox/focus.md
```

## Short Codes

| Code | Purpose | When |
|------|---------|------|
| `rrr` | Create retrospective | End of session |
| `/snapshot` | Quick capture | Anytime |
| `/trace [name]` | Find project | When searching |
| `/recap` | Fresh context | New session |

## Focus States

| State | Meaning |
|-------|---------|
| `working` | Actively doing task |
| `focusing` | Deep work, don't interrupt |
| `pending` | Waiting for input |
| `completed` | Task done |

## Activity Log Format

```
YYYY-MM-DD HH:MM | STATE | description
```

Example:
```
2025-12-21 14:30 | working | Implement review gate
2025-12-21 15:00 | completed | Review gate done
2025-12-21 15:05 | working | Fix broken symlinks
```

## Retrospective Template

```markdown
# Session Retrospective - YYYY-MM-DD

## Summary
[What was accomplished]

## Key Decisions
- Decision 1
- Decision 2

## Lessons Learned
- Lesson 1
- Lesson 2

## Next Steps
- [ ] Task 1
- [ ] Task 2
```

## Context Management

### Handoff Pattern

When context is full:
1. Write summary to `ψ/inbox/handoff/`
2. Include: state, progress, next steps
3. New session reads handoff first

### Knowledge Flow

```
Working → Log → Retrospective → Learning → Reference
```
