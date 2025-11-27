## Claude:

### Disable by default
`~/.claude/settings.json`

```json title=~/.claude/settings.json
  "disabledMcpjsonServers": [
    "atlassian",
    "brave-search",
    "chrome-devtools",
    "figma-desktop",
    "github",
    "n8n",
    "nixos",
    "sentry",
    "todoist"
  ]
```

### Enable per agent, example:
`~/.claude/agents/ui-engineer.md`

```md title=~/.claude/agents/ui-engineer.md
---
name: ui-engineer
description: |
  UI/UX engineer specializing in component design, accessibility, responsive layouts, and design systems. Focuses on user experience and visual polish.
tools: [Glob, Grep, Read, Write, Edit, MultiEdit, WebSearch, WebFetch, TodoWrite, Bash, mcp__context7, mcp__figma-desktop, mcp__github]
model: sonnet
color: cyan
---
# UI Engineer
```

## Opencode

### Disable by default
`~/.config/opencode/config.json`

```json title=~/.config/opencode/config.json
"tools": {
    "atlassian*": false,
    "brave-search*": false,
    "chrome-devtools*": false,
    "figma-desktop*": false,
    "github*": false,
    "n8n*": false,
    "nixos*": false,
    "sentry*": false,
    "todoist*": false
  }
```

### Enable per agent
`~/.config/opencode/agent/ui-engineer.md`

```md title=~/.config/opencode/agent/ui-engineer.md
---
description: UI/UX engineer specializing in component design, accessibility, responsive layouts, and design systems. Focuses on user experience and visual polish.
mode: all
tools:
  context7*: true
  figma-desktop*: true
  github*: true

---
```
