---
name: rules-review
description: Reviews the change in the working tree against our rules, with a fresh Claude that never saw this session.
disable-model-invocation: true
allowed-tools: Bash(${CLAUDE_SKILL_DIR}/command *)
---
Run `${CLAUDE_SKILL_DIR}/command $ARGUMENTS` from the repository of the change, in the background, and wait for it to finish, since a review can take several minutes. It prints the breaches it keeps on stdout, and its progress on stderr.

Show me each breach as it printed it, then say which ones you would fix and why. Change nothing until I say which to fix.
