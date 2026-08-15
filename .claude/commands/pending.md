# /pending - Show Pending Tasks

See what's waiting for you.

## Usage

```
/pending
```

## What It Shows

1. WIP.md contents
2. GitHub issues assigned to you
3. TODO comments in code
4. Uncommitted changes

## Output

```markdown
## 📋 Pending Tasks

### From WIP.md
- [ ] Task 1
- [ ] Task 2

### GitHub Issues
| # | Title | Priority |
|---|-------|----------|

### Code TODOs
| File | Line | Comment |
|------|------|---------|

### Uncommitted
[git status summary]
```

## Priority Order

1. Blocking issues (urgent)
2. WIP tasks (current)
3. Issues (backlog)
4. TODOs (cleanup)
