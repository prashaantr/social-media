# Research

Notes that help me find something worth making. Curious and friendly, never a news feed to keep up with.

**This folder holds blank templates. The notes themselves are private by default.**

- `topics/`: one file per question, such as `short-name.md`. Update it as I learn more.
- `weekly/`: one file per week, named after its Monday, such as `2026-12-28.md`. Three signals at most, and a quiet week is fine.

To start a note, run the one you need from the top of this repository. These find the private folder from any worktree, and fail if it isn't there. If that happens, stop and ask.

```sh
private="$(dirname "$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")")/social-media-private"
cp -n research/topics/_template.md "$private/research/topics/short-name.md"
cp -n research/weekly/_template.md "$private/research/weekly/YYYY-MM-DD.md"
```

## Keep these four things apart

| Label | Meaning | Needs |
|---|---|---|
| **Observed** | What a source says or shows | Link, date published, date checked, and what it doesn't show |
| **My read** | What I think it means | To say it's a guess |
| **Idea** | Something I could make or show | No proof, but never written as a fact |
| **Date** | Something that is scheduled | Link to whoever announced it; otherwise "unconfirmed" |

A trend means people are asking about something now. It doesn't mean it's true, or that a post about it will do well.

Video formats and creators to watch go in the private `trends.md`, not in a weekly note.

## If I decide to share a note

Only when I approve that specific note:

1. Make a clean copy with public sources only. Leave out messages, friends' questions, my own numbers, raw reactions and unshared plans.
2. Show me the exact copy.
3. Once I approve it, copy it here. Git ignores every new file under `research/`, so it has to be added by name: `git add -f research/topics/short-name.md`. From then on Git tracks it, and later edits are no longer hidden.
