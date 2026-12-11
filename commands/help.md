---
description: Show this session's org, Recall's commands, and the plugin's version and how to update it.
allowed-tools: Bash(node:*)
---

```
!`node "${CLAUDE_PLUGIN_ROOT}/dist/recall.mjs" help --data "${CLAUDE_PLUGIN_DATA}" --session "${CLAUDE_SESSION_ID}"`
```

Reply with exactly the output above in a code block, and nothing else.
