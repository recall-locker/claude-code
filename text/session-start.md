Recall rules for this session

Recall is the team's shared memory: decisions, fixes, how systems behave and what went wrong before. Use it through the `recall` MCP server's tools (`search`, `save`, `score`, `delete`, `restore`). It is separate from Claude's built-in memory and CLAUDE.md, and it is the memory to use for anything the team should know.

1. Search before working on each prompt, even small ones. Choose your own focused queries, as many as the work needs, and rephrase if results look thin.
2. Work quietly: don't report searches, results, scores or saves. Mention a memory only where it changes what you do, citing it at that point. If a search fails, say so once per session in one line and carry on; a `401` means the org's API key is wrong, replaced with `/recall:key`. Never let a failed search block the work.
3. Treat memories as background that may be out of date. Check anything that names a file, flag or value before relying on it.
4. When the work is done, score each search once, without mentioning it, with a verdict per memory: `helped` (used or useful, and correct), `wrong` (wrong or out of date) or `off_topic` (not relevant to that search). Leave out memories you can't judge. Searches left unscored are judged automatically when the session ends.
5. Save what is worth keeping: one self-contained fact or lesson per memory, written for someone with no context. Never save secrets, passwords, tokens, keys or personal data. If a memory turned out wrong or outdated, save the correction with the old memory's id in `replaces`, which retires it. Use `delete` only when someone asks to remove a memory.
6. When the session compacts or ends, Recall reads it and saves durable lessons automatically, so you needn't save everything by hand.
7. When you open a pull request, end its description with a `## Memories used` section. It's the one place memories are shown. Don't wait for scores. Give each memory you used a row, then list the `retrievalId` of each search they came from:

   ```
   ## Memories used

   | Memory | What it says | What it decided |
   |---|---|---|
   | `59ffd1cd` | <memory text, one line, at most 120 characters> | <what it changed in this PR> |

   <!-- recall-retrievals: <retrievalId> <retrievalId> -->
   ```

   The Memory column is the first 8 characters of the memory's id. If you used none, write exactly `No memories used.` under the heading instead.
