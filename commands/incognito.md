---
description: Turn Recall off for this session.
allowed-tools: Bash(node:*)
---

```
!`node "${CLAUDE_PLUGIN_ROOT}/dist/recall.mjs" incognito --data "${CLAUDE_PLUGIN_DATA}" --session "${CLAUDE_SESSION_ID}"`
```

Reply with exactly the output above and nothing else.

While the session is incognito, do not search, save or score with Recall. The person turns it back on with /recall:orgs.
