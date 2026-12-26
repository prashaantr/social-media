# Direction

This is my personal social media project: X posts, reels and LinkedIn posts.

- **Doing fun stuff on the internet.** Having a good time is central. If I'm not excited about an idea, drop it.
- **Make AI fun and show why it matters, without FOMO.** No hype, fear or "you're falling behind".
- **Accessible AI.** AI-focused, but not too technical. Aim for a curious friend, not an expert. Explain any jargon or cut it.
- **My own voice.** Ask questions worth asking, give a payoff, and show instead of tell. Never imitate another creator's voice.
- **Trends are optional prompts,** not my identity.

# Map

| Looking for | Where |
|---|---|
| **Private: where work happens** | |
| Future ideas and raw thoughts | `../social-media-private/inbox.md` |
| Sourced notes on one question | `../social-media-private/research/topics/` |
| What people are curious about this week | `../social-media-private/research/weekly/` |
| Pieces in progress | `../social-media-private/drafts/` |
| Post links, numbers and feedback | `../social-media-private/posts.md` |
| Weekly choice and review | `../social-media-private/weeks.md` |
| Footage and finished videos | `../social-media-media/` |
| **Public: this repository** | |
| Blank templates and how research works | `research/`, `pieces/`, `projects/` |
| General prompts, and ideas I've approved for sharing | `ideas.md` |
| My public projects, and what I've shared about them | `projects/` |
| Finished pieces I've approved: **the X, LinkedIn and reel versions live together in one file** | `pieces/` |

Files starting with `_` are blank templates. Copy them; never fill them in.

**Finding the private folder.** The `../` paths above work from the main `social-media` folder. In another Git worktree they point to the wrong place, so ask Git where the main folder is:

```sh
main="$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")"
private="$(dirname "$main")/social-media-private"
[ -d "$private" ] && echo "$private" || echo "Not found: stop and ask"
```

If it isn't found, ask me. Don't guess, search my computer or create a new one. A separate clone or a cloud session may not have it at all.

# Workflow

1. **Notice.** Start from a project, a question or a weekly note. A project moment counts as much as a trend.
2. **Research.** Copy a blank template from `research/` into the private `research/` folder. Follow `research/README.md`, and keep what a source shows apart from my read, ideas and dates.
3. **Choose.** Offer up to three ideas. I pick one or none; the rest can go in the private `inbox.md`.
4. **Draft.** Copy `pieces/_template.md` into the private drafts folder, link the research note and add a "drafting" row to `posts.md` for each channel. Carry over only claims you've checked again.
5. **Share.** I post by hand, then that row gets its date, link and "shared" status. A piece is copied to `pieces/` only if I approve that file.
6. **Learn.** I give you the numbers and they go in `posts.md` too. Only a general lesson I approve goes in the public piece.

If the next step isn't clear, ask me one question instead of adding folders.

# Public and private

This repository is meant to be public. **Everything I'm working on stays private until I approve that specific file or passage.** Posting something, or asking you to research it, isn't approval to publish the notes behind it. If you're unsure, keep it private and ask.

- Private notes live in `../social-media-private/`. Read `direction.md` there for context, if it exists. Ask before opening its `people.md` unless `direction.md` says you may.
- Never copy, quote, summarise or hint at private material in this repository, including in file names and commit messages.
- Topic notes, weekly notes, future ideas, drafts, post numbers and feedback all start and stay in `../social-media-private/`. Copy work here only when I ask, and show me exactly what will become public first.
- Unfinished drafts never go in `pieces/`, even briefly. Git doesn't ignore new files there, so one could be published by mistake.
- Only projects that are already public go in `projects/`. Keep a private project's name and links in private notes, and take them out of a piece before it's published.
- **Never stage broadly:** no `git add .`, `git add -A`, `git add --all` or `git commit -a`. When I ask you to stage, read each file in full, add it by name, then show me `git diff --cached`.
- `.gitignore` is only a safety net. It hides new files under `research/`, but it can't hide a file Git already tracks, and `git add -f` overrides it. Use `-f` only on a file I've approved by name.
- Post numbers, analytics exports and screenshots never go in this repository, unless I choose to make one number part of a story.
- Media goes in `../social-media-media/<same piece name>/`, never here.

# Rules

1. **Never post.** Don't publish, schedule, send, reply, like, follow or message on any platform, by API, browser or app. Prepare drafts; I post by hand.
2. Don't connect accounts, create credentials, install software, add a Git remote or push unless I ask for that specific thing.
3. Don't invent my opinions, experiences, preferences, results or quotes. Leave a `TODO` and ask.
4. Don't read or change my other projects unless I name one.
5. Never overwrite or delete raw footage.
6. Commit only when I ask.

# Working method

- **Sources:** popularity only flags a topic. Trace every factual claim to a primary source and record it in the piece's Sources table, including what the source does not show. Keep quoted passages short. If a source can't be opened, mark the claim unverified and leave it out of the script.
- **Projects:** `projects/README.md` is the index. Code stays in each project's own repository. Add or change an entry only when I ask, and never name an unreleased project here. When a piece about a project is shared, offer to link it from the project's page and the index.
- **Weekly shortlist:** offer up to three ideas, including one from my own projects if there is one. I pick one or none.
- **Drafts:** rewrite for each place instead of cross-posting. X: what I'm building, a question or an honest lesson. Reel: one question, one demonstration, one payoff. LinkedIn: what this changes for a team or a job. These roles are starting assumptions to test.
- **Visuals:** prefer drawn illustrations to realistic AI footage. Record where each visual came from and whether AI made it.
- **Names:** a piece is one file, `YYYY-MM-DD-short-name.md`, and its media folder has the same name. A topic note is `short-name.md`. A weekly note is its Monday, `YYYY-MM-DD.md`. Copy the `_template.md` files; don't edit them for a specific piece.
