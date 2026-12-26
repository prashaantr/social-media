# social-media

Doing fun stuff on the internet: accessible AI, in my own voice.

This is the public workshop behind my X posts, reels and LinkedIn posts.

- `ideas.md`: prompts, and what I'm making
- `research/`: how I research, with blank templates for topic notes and weekly notes
- `projects/`: an index of what I'm making, linking each project's code to what I've shared about it
- `pieces/`: one file per finished piece, with its sources, script and posts
- `CLAUDE.md`: the map, workflow and rules for the AI assistants I work with (`AGENTS.md` points to it)

AI helps with research, drafts and editing. I choose the ideas, check the work and share it by hand.

## What stays out

Everything here should be safe for a stranger to read. Two sibling folders are not part of this repository:

- `../social-media-private/`: raw thoughts, future ideas, conversations, research notes, post numbers and drafts
- `../social-media-media/`: footage and finished videos

`.gitignore` catches some mistakes, but it can't hide a file Git already tracks, and `git add -f` overrides it. It doesn't replace reading what's about to be committed.

## How to use it

1. Open a terminal here and run `claude`.
2. Start pieces in the private folder. Its README has the commands.
3. Copy a piece here only when it's finished and ready for strangers. Unfinished drafts stay in the private folder.
4. Read each file you want to publish, then stage only those files, by name:

```sh
git status --short --untracked-files=all
git add pieces/2026-12-28-short-name.md
git diff --cached
```

5. Commit only if that last command shows exactly what you reviewed. Never use `git add .`, `git add -A` or `git commit -a`: they also pick up changes you haven't read.

Git keeps history, so deleting something later doesn't remove it from earlier commits. This repository isn't a backup of the other two folders: back up all three.
