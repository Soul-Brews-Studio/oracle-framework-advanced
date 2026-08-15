# /trace - Find Project Across History

Search for a project across git history, files, issues, and retrospectives.

## Usage

```
/trace [name]         # Find project by name
/trace incubation     # Show all projects status
```

## What It Searches

1. Current repo files
2. Git history (commits, creates, deletes)
3. GitHub issues
4. Other repos (ghq)
5. Retrospectives & learnings

## Output

```markdown
## 🔍 /trace: [PROJECT]

### 📍 Locations Found
| Source | Path | Status |
|--------|------|--------|

### 📅 Timeline
| Date | Action | Commit |
|------|--------|--------|

### 📂 Current Files
[list of matching files]
```

## When to Use

- Can't remember where code went
- Looking for old project
- Tracking graduated projects
