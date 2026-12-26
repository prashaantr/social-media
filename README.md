# social-media

Doing fun stuff on the internet: accessible AI, in my own voice.

This is the public workshop behind my X posts, reels and LinkedIn posts.

- `ideas.md`: prompts, and what I'm making
- `projects/`: an index of what I'm making, linking each project's code to what I've shared about it
- `pieces/`: one file per finished piece, with its sources, script and posts
- `CLAUDE.md`: direction and rules for the AI assistant I work with

AI helps with research, drafts and editing. I choose the ideas, check the work and share it by hand.

## What stays out

Everything here should be safe for a stranger to read. Two sibling folders are not part of this repository:

- `../social-media-private/`: raw thoughts, conversations, research notes and drafts
- `../social-media-media/`: footage and finished videos

`.gitignore` catches some mistakes, but it doesn't replace reading what's about to be committed.

## How to use it

1. Open a terminal here and run `claude`.
2. Start pieces in the private folder. Its README has the commands.
3. Copy a piece here only when it's ready for strangers.
4. Read each file you want to publish, then stage only those files, by name:

```sh
git status --short --untracked-files=all
git add pieces/2026-12-28-short-name.md
git diff --cached
```

5. Commit only if that last command shows exactly what you reviewed. Avoid `git add -A` and `git add .`, which also pick up files you haven't read.

Git keeps history, so deleting something later doesn't remove it from earlier commits. This repository isn't a backup of the other two folders: back up all three.
