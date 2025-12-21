# Subagent Documentation

## Available Agents

| Agent | Model | Purpose |
|-------|-------|---------|
| `context-finder` | Haiku | Fast search through git, files, history |
| `oracle-keeper` | Opus | Mission alignment, philosophy check |
| `security-scanner` | Haiku | Detect secrets before commits |
| `repo-auditor` | Haiku | Check file sizes, repo health |
| `coder` | Opus | Write code from specs |
| `executor` | Haiku | Run bash commands |

## When to Use Subagents

| Task | Use Subagent? | Why |
|------|---------------|-----|
| Search 5+ files | ✅ Yes | Parallel, saves context |
| Bulk operations | ✅ Yes | Haiku cheaper |
| Single file edit | ❌ No | Main agent faster |
| Writing content | ❌ No | Needs full context |

## Usage Pattern

```
Task tool with:
  subagent_type: context-finder
  model: haiku
  prompt: "Search for X in Y"
```

## Context Finder

Fast search for:
- Git history
- File contents
- Retrospectives
- Issues

```bash
# Example searches
git log --all --oneline --grep="keyword"
grep -ril "keyword" ψ/memory/
```

## Security Scanner

Run before commits:
- Check for API keys
- Check for passwords
- Check for private data

## Repo Auditor

Check before commits:
- Large files (>1MB)
- Data files (.csv, .db)
- Generated files

## Delegation Pattern

```
Main Agent
    ├── Dispatch to Haiku (bulk work)
    ├── Haiku returns summary
    └── Main reviews + approves
```

**Anti-pattern**: Subagent writes, main just commits
**Correct**: Subagent gathers data, main writes everything
