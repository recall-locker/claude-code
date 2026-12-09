---
description: Add a Recall org with its API key.
allowed-tools: Bash(node:*)
---

```
!`node "${CLAUDE_PLUGIN_ROOT}/dist/recall.mjs" key --data "${CLAUDE_PLUGIN_DATA}" --session "${CLAUDE_SESSION_ID}"`
```

If the output above says to call the `key` tool, call it (load it with ToolSearch if it is deferred) and reply with exactly what it returns in a code block, and nothing else. Otherwise reply with exactly the output above in a code block, and nothing else. Never ask the person to paste a key into the chat.
