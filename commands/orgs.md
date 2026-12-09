---
description: Choose this session's Recall org, or remove one.
argument-hint: "[remove <org>]"
allowed-tools: Bash(node:*)
---

```
!`node "${CLAUDE_PLUGIN_ROOT}/dist/recall.mjs" orgs --data "${CLAUDE_PLUGIN_DATA}" --session "${CLAUDE_SESSION_ID}" "$ARGUMENTS"`
```

If the output above says to ask the person, do exactly what it says. Otherwise reply with exactly the output above in a code block, and nothing else. Never ask the person to paste a key into the chat.

After a switch, Recall's searches and saves go to the new org. After a switch to incognito, do not search, save or score until the person switches back.
