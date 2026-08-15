# /jump - Switch Topics

Signal a topic change while maintaining connection.

## Usage

```
/jump [new topic]
/jump           # return to previous topic
```

## What It Does

1. Save current topic to stack
2. Switch focus to new topic
3. Update focus.md

## Example Flow

```
Working on: authentication
/jump urgent bug fix
→ Stack: [authentication]
→ Focus: bug fix

/jump
→ Pop: authentication
→ Focus: authentication (resumed)
```

## Output

```markdown
## 🔀 Topic Jump

**From**: [previous topic]
**To**: [new topic]
**Stack depth**: [N]

*Use `/jump` to return*
```

## Why Use Jump

- Maintain context when interrupted
- Track topic switches
- Easy return to previous work
