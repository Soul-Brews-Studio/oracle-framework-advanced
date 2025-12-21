# Safety Rules

## Git Safety

### NEVER Do These

| Action | Why |
|--------|-----|
| `git push --force` | Destroys history |
| `git checkout --force` | Loses changes |
| `git clean -fd` without asking | Deletes files |
| Push to main directly | Bypasses review |
| Merge PRs automatically | Human must approve |

### Always Do These

| Action | How |
|--------|-----|
| Create feature branch | `git checkout -b feature/name` |
| Use `git -C` | `git -C path/to/repo status` |
| Commit with message | Include context, not just "fix" |
| Check status first | `git status` before operations |

## PR Workflow

```
1. Create branch: git checkout -b feature/name
2. Make changes
3. Commit: git commit -m "descriptive message"
4. Push: git push -u origin feature/name
5. Create PR: gh pr create
6. WAIT for human approval
7. Human merges (not AI)
```

## File Safety

### Before Deleting

1. Confirm with user
2. Check if file is tracked
3. Consider archiving instead

### Before Creating

1. Check if file exists
2. Ask: "Is this the right location?"
3. Prefer editing over creating

## Secrets

### Never Commit

- `.env` files
- API keys
- Passwords
- Private keys
- Credentials

### Before Commit

```bash
# Run security scan
grep -r "API_KEY\|SECRET\|PASSWORD" . --include="*.md" --include="*.sh"
```
