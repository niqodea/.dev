---
name: linear
description: Reads the issues, projects, teams and inbox of the user's Linear workspace, with the read-only linear CLI. Use when the user mentions Linear, an issue ID like ENG-123, a Linear link, or the issue of a git branch.
---
Run the CLI as `${CLAUDE_SKILL_DIR}/command`.

Quick start:

- The user's open issues: `${CLAUDE_SKILL_DIR}/command issues --assignee me`
- Open issues of a team, project or person, the latest updated first: `${CLAUDE_SKILL_DIR}/command issues --team ENG --cycle`, `${CLAUDE_SKILL_DIR}/command issues --project 'Mobile app'`, `${CLAUDE_SKILL_DIR}/command issues --assignee alice --state Done`
- An issue in full, with its sub-issues, relations, linked PRs and comments, by ID, copied link or git branch: `${CLAUDE_SKILL_DIR}/command issue ENG-123`, `${CLAUDE_SKILL_DIR}/command issue "$(git branch --show-current)"`
- Issues whose text matches, open or closed: `${CLAUDE_SKILL_DIR}/command search 'login timeout' --limit 20`
- Inbox notifications the user has not read: `${CLAUDE_SKILL_DIR}/command unread`
- Teams with their current cycle, and the active projects: `${CLAUDE_SKILL_DIR}/command teams`, `${CLAUDE_SKILL_DIR}/command projects`
- Save a file an issue or comment shows, at a `https://uploads.linear.app/…` link, to a new file: `${CLAUDE_SKILL_DIR}/command download '<link>' /tmp/image.png`

`issues` lists only open issues unless given `--state`, and gives the latest updated 50 unless given `--limit`, and `search` the first 20 unless given `--limit`. Each says on stderr, before the results, when it left some out.

For anything else, run `${CLAUDE_SKILL_DIR}/command --help`, and `${CLAUDE_SKILL_DIR}/command <command> --help` for options.
