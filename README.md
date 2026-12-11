# Recall for Claude Code

## Install

1. Get a Recall API key from a Recall owner at your organization.
2. In Claude Code, run:

```
/plugin marketplace add recall-locker/claude-code
```

```
/plugin install recall@recall
```

3. Enter your API key when asked.
4. Restart Claude Code.

## Update

1. In Claude Code, run:

```
/plugin marketplace update recall
```

```
/plugin update recall@recall
```

2. Restart Claude Code.

### Update automatically

In Claude Code, open `/plugin`, choose **Marketplaces**, select `recall` and turn on auto-update.

### Check installed version

In a terminal, run:

```
claude plugin list
```

The `recall@recall` entry shows its version. The latest version is the `version` in [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json). If yours is older, follow the update steps above.

## Using Recall with multiple keys and organizations

A Recall key belongs to one organization and one person. To use Recall with another org, copy a key and then run `/recall:key`.

- `/recall:key`: add an org with its key.
- `/recall:orgs`: choose the org for this session. The choice is remembered for the repository. `/recall:orgs remove <org>` removes one.
- `/recall:incognito`: turn Recall off for this session. `/recall:orgs` turns it back on.
- `/recall:feedback [feedback]`: send feedback about Recall to the people who make it. It goes with your org's name, the plugin's version and your key's email, unless you ask to send it without your email; that choice is remembered on this computer.
- `/recall:help`: this session's org, the commands, and the plugin's version and how to update it.
- `RECALL_INCOGNITO=1 claude`: start a session incognito.

With several orgs, Claude asks which one to use as the session opens, the first time you work in a repository.

## Bugs and requests

Please open an issue. This repository is published automatically from a private one, one commit per release, so
pull requests can't be merged here: the next release overwrites every file.
