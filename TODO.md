# TODO

## claudio

### Before going public

- Review claudio's commits from `3969e90` to `a6b83bb` with fresh eyes, and remove the complexity they added. In this repo they are the submodule bumps from `bb6dda4` to `95b624e`, about 2,500 lines across 17 files. They started as queueing messages with Ctrl+Q and grew into a chain of fixes, each with its own contract checks and `fake-claude` changes. For each part, ask whether a simpler design does without it.
  - claudio `1615be8`, on `main` since 4 December, already removed send now and the wait for the moves' answers.

- Handle the heartbeat that Claude Code 2.1.323 and later sends every 30 seconds while hooks run long in `claude -p`. claudio shows it as an unknown message. Its shape is undocumented, so first capture one with a hook that sleeps over 30 seconds and the debug log. Then show on the label row that a hook runs, and add a contract check.

- Show the plugin load errors that Claude Code 2.1.323 and later lists in `init.plugin_errors`.

- Tell the user that the Claude sign-in is about to expire, as a notice with the dates and `claude auth login`, not as a red failure. `claude --print` writes `Warning: this sign-in ends between <date> and <date>` a few days before. claudio shows every line of Claude Code's error output as a failure, since `push_stderr` in `src/render.rs` assumes Claude Code writes there only on failure. First check how stream mode reports the warning: on the error output, or as its own message.

- Test claudio in kitty, Alacritty, WezTerm, iTerm2 and GNOME Terminal, above all how a resize treats the input box. Then list the terminals that work in the README's "Good to know", replacing the line that says claudio is tested only in tmux.

- Decide how to show tabs. claudio shows a tab as one space, so the cut at 88 columns counts right, but tab indentation, as in Go code or a Makefile, shows flattened. less (`-x`), bat (`--tabs`) and vim (`tabstop`) replace a tab with spaces up to the next tab stop, every 8 columns by default. Emoji sequences, like flags, also take different widths in different terminals.

- Find out which features of the interactive Claude Code people use most, and check which ones claudio covers. Candidates from Claude Code's changelog: `/btw` (seems not to work in `claude -p`), `/loop` and the scheduled tasks in `/tasks`, `/goal`, `/rewind`, `/fork`, `/diff`, `/context` and `/help <command>`.

- Release claudio 0.1.0 the way v0.1.0-rc.1 was released:
  - In one commit, set the version to 0.1.0 and make the README install claudio with `curl --proto '=https' --tlsv1.2 -LsSf https://github.com/niqodea/claudio/releases/latest/download/claudio-installer.sh | sh`. This link works only once a release that is not a pre-release exists.
  - Push the tag `v0.1.0`.
  - The README tells macOS users who download an archive by hand to run `xattr -d com.apple.quarantine claudio`. Gatekeeper kills the unsigned binary otherwise, and signing it needs a paid Apple Developer account.

- Publish claudio 0.1.0 to crates.io: check that the name `claudio` is free, drop `publish = false`, and keep the test programs `fake-claude` and `pty-relay` from installing with it.

### Watch

- Watch the TODO on bare mode in claudio's `src/claude_code.rs`. Claude Code's docs say `--bare` will become the default for `-p`, and bare mode ignores the subscription login. The Claude Code release that makes it the default needs claudio to turn it back off.

- Watch the note on `Setup::Hermetic` in claudio's `src/contract.rs`. The hermetic checks run with Claude Code's default flags, while a user's session gets the flags Anthropic serves, so the two can differ without a new Claude Code version.

### Later

- Refuse a command that Claude Code does not have, like `:mode auto`, on the command line itself: Enter keeps the line open and says `Claude Code has no command /mode`. Today Claude Code passes an unknown command to Claude as a message, which costs a turn. Check against the commands Claude Code lists for the session, the list Tab completes from, which does not go stale the way the list `docs/design.md` rules out would.

- Test a request that the real Claude Code withdraws; so far only the fake one has (`FAKE_WITHDRAW`). Start claudio, let Claude ask something, answer from another client through Remote Control, and check that claudio marks the request withdrawn in place and keeps what was written on it. First find out whether Remote Control reaches a session in print mode (`claude -p`).

- List the background tasks in the status view (Ctrl+S), each with the tag of the call that started it and its description. The label row only counts them (`B<n>`). Let Ctrl+K stop the selected task, once it is clear how the status view takes keys.

- Design the full view (Ctrl+O) as a whole, since it grew line by line: what it shows for each call and result, how a subagent's calls (`#01#03`) and report read in it, and whether its tags are worth keeping.

- Give the result lines of more tools their own form, read from `tool_use_result`, as claudio already does for the answers of `AskUserQuestion`. Examples: an edit's diff, a command's exit code. The Agent SDK's `sdk-tools.d.ts` types the output of each built-in tool, like `AskUserQuestionOutput`. Other tools, like MCP tools, keep their text line.

- Name a subagent by its tag when Claude messages it by name. Today the line shows the name as written. Claude Code renames a subagent whose name a running one holds, like `reviewer-2`, and frees a name only some time after its holder ends, so claudio cannot tell which subagent a name reaches. The SDK reports the given name nowhere (`AgentOutput` in `sdk-tools.d.ts`, `SDKTaskStartedMessage` in `sdk.d.ts`), and no issue asks for it.
  - Lead: https://github.com/anthropics/claude-code/issues/100198 says Claude Code writes a subagent's display name to `subagents/agent-<id>.meta.json` beside the transcript. This is undocumented and may hold the description instead of the given name, so check it before relying on it, or ask on that issue.

- Find out what SendMessage reaches and make its line clear. Besides subagents, Claude Code sends it to the main agent, teammates and other Claude sessions, on the machine or in the cloud. claudio shows any target other than a known subagent's id as written.

- Bound the list of subagents (`Work::subagents` in `src/work.rs`), which grows by about 100 bytes per subagent. claudio keeps an ended subagent so that its tag names it again if Claude resumes it. Claude Code forgets an ended subagent after a while and reloads it from its transcript on disk on a resume, which claudio cannot read.

- Make the vi motions treat a letter and the accents after it, like `e` and U+0301, as one character, as vim does. Such text comes mostly from pastes, like macOS file names. Today `l` or `e` can stop on the accent alone (`src/vi.rs`, Known differences from vim).

- Consider keeping inline code whole when the terminal wraps prose at spaces, since a break at a space inside it reads as two pieces of code. Inline code longer than a row would wrap at the edge, as code blocks do (see `prose_wrap` in `src/markdown.rs`). The terminal needs a way to learn which spaces not to break at. A no-break space (U+00A0) would work but copies as a different character, so this likely needs its own mark next to `OSC 2029`.

- Consider drawing the question view below the conversation instead of on the alternate screen, so the conversation that led to the questions stays in view.

- Reconsider bold for code. Elsewhere bold marks what to read first, like headings, tool names and the option under the cursor. Backticks already tell code from strong text, so bold code is the first use to drop if bold gets crowded.

- Split `src/input_line.rs`, `src/protocol.rs` and `src/vi.rs`, of 2,300 to 2,500 lines each, into modules by concern.

- Offer claudio through Homebrew. cargo-dist can generate the formula in a tap repository, like `niqodea/homebrew-tap`.

- Commit a generator for the README's animated picture of a session, so the picture follows claudio's look. The generator gives `fake-claude` the session's turns, runs claudio in its own tmux server, captures the pane with its colors at short intervals, and writes an SVG with SMIL animations. A test then fails when the committed SVG differs from the generator's output.

- Ask Anthropic to add to the `get_usage` answer the time Claude Code fetched its numbers, which `/usage` already shows. claudio could then stop reading the copy of the usage in Claude Code's config file.

- Consider jumping between the user's messages in the full view with less's tags, which a `/` search leaves alone. claudio would write a ctags file with the line of each message, newest first, and start less with `-T <file> -t <tag>`, so `t` goes back a message and `T` forward. On hold: in less 581, `t` and `T` count from the last tag jumped to, not from the line in view, so after a scroll or a search the next jump lands somewhere unexpected.

- If someone asks for it, ring the terminal's bell (ASCII 7) when Claude's turn ends and when a request starts waiting. tmux marks the window with `monitor-bell`, and `bell-action` decides whether the window in view rings too. The turn ends where `Output::note_state` goes back to `Status::Idle`, and a request arrives as `Event::Ask` in `read_claude`. A flag in `Output`, taken by the input loop next to `take_text`, rings once for requests that arrive together.

## Claude setup

- Compare `claudio-lean` with `claudio`, following the Freehand paper (https://arxiv.org/abs/2612.02442, `claude/research.md`). In the paper, a harness with a short prompt describing the runtime and few tools beat Claude Code with Opus 5.5. `claudio-lean` passes `claude -p` our prompt with `--system-prompt-file` and the tools to keep with `--tools`, and `claude/research.md` says why each tool stays. It differs from Freehand in three ways: Bash keeps Claude Code's long description, Claude Code owns the transcript, and no meter of context, tokens, cost and time follows each turn (maybe a hook could add one).
  - M-; starts `claudio-ab`, which picks `claudio` or `claudio-lean` at random per session. After a few weeks, have the miner compare the corrections and the tokens per session of the two, telling them apart by the lean prompt in each transcript. Use only sessions from 5 December on, when the settings changed too. Label each correction with its mode in `claude/mine/run`, and compare the themes the miner groups corrections into. Look in particular at the three rules of Claude Code's default prompt that lean mode drops: minimal changes, no defensive code, and comments only for a non-obvious why.
  - If lean mode stays, try trimming Bash's description with tweakcc (https://github.com/Piebald-AI/tweakcc), which patches tool descriptions in Claude Code's binary and could patch claudio's pinned copy. Our own bash tool through MCP would lose the per-command permission rules, background commands with their notifications, and claudio's rendering of Bash calls.
  - If lean mode stays, revise the three notes in `claude/research.md` that assume Claude Code's default prompt: not repeating what it already asks for, searching it before adding an instruction, and that it discourages asking the user.

- Decide whether to keep Claude Code's memories or drop them (`autoMemoryEnabled: false`) and rely only on explicit instructions. Claude writes memories without review, and they load in every session of their project. The miner reads the feedback memories as evidence for rule proposals, but finds the same corrections in the transcripts.
  - Leaning toward: keep only the memories that are rules, drop the ones on project state, and search past sessions with a ready-made tool over the transcripts, like clio (https://github.com/linhn0617/clio) or claude-session-search (https://pypi.org/project/claude-session-search/). "The bitter lesson for agent memory" (https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) found that search over raw logs matches memory systems that extract facts.

- Give each Claude loop its own interval in a file next to its body, like `claude/loop/bodies/inbox.interval`, once a second loop needs a pace other than 30 minutes. Today the interval sits inside `CLAUDE_LOOP_COMMAND`, so it applies to every loop. After the change, the variable names only the program, like `claudio`, and `,claude-loop` adds `"/loop <interval>"`.

## CLIs and approval

- Make slack, discord and outlook in `claude/clis` work on Debian. They keep their tokens in the macOS Keychain, which pass, from the `utils` module, could replace on both systems. outlook also saves the refresh token it gets back, so it needs to write to pass as well as read.

- Add `--json` to the reading commands of slack, discord and outlook, printing the API's response as it came, so Claude can see what the text formatters leave out. Today discord keeps only the title and description of a bot's embeds, slack drops attachments other than shared messages, the calendar shows no attendees, description or meeting link, and outlook's text version of a body may drop link URLs. The text stays the default, since it costs less context. Writes keep their fixed commands, since the person approving a change reads it through `describe`, which could not explain every field of a raw request.

- Add a Linear CLI to `claude/clis`, to read and check the backlog.

- Write a `keys` CLI that makes each API key a named fact, like `dev livekit`, instead of a line in a `.env` file. First compare with `op run` and `op://` references, which already inject 1Password secrets into a command, and write the CLI only for what they lack, like the short names. The keys live in pass or 1Password, so no plaintext file holds them, and the CLI never prints a value by default:
  - `keys list` prints the environments, services and variable names, with no values.
  - `keys run dev livekit -- <command>` runs the command with `LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET` in its environment, so the values reach the process but not the terminal, the shell history or Claude's transcript.
  - `keys set dev livekit` reads the values from a hidden prompt, and `keys check dev livekit` calls the service to say whether the key still works.

- Decide whether `claude/install-bin` should keep installing the CLIs in `claude/clis`, or whether each CLI should describe its own install step.

- Once two or three CLIs need a warning, make it a field that `,claude-approval` highlights, like the new thread replies the slack CLI's `describe` shows.

- Give `,claude-approval` a `status`, like Claude's side has, to see what was decided outside the answering screen.

- Consider making approval and ports work outside a project, like in the tmux `~` session. Both need `DOTDEV_PROJECT` today:
  - approval: `read_queue_directory` in `claude/approval/src/lib.rs` puts the queue in the project's atdir and fails without a project, and `run_change_hook` skips the status line hook.
  - ports: `,get-project-port-range` picks a range from the project's name and fails without a project, and so do `,get-project-port` and `,list-project-listeners`, which call it.

- Make approval wait for an action to end, instead of polling every 10 ms and stopping the action after 60 s.

- Move the commands no person types from `~/.local/bin` to `~/.local/libexec`, as the `,tmux-*` ones and `claude-approval-request` already are.

## tmux

- When a narrower pane rewraps lines into more rows, tmux pushes the top of the screen into the scrollback even when empty rows sit below the cursor, while a shorter pane uses those empty rows first (`screen_resize_y`). This leaves copies of claudio's label row in the scrollback (claudio's `tests/resize.rs`), and of wide shell prompts. Open an issue asking whether this is intended before writing a fix. The fix drops the empty lines below the cursor after the reflow in `screen_resize_cursor` in `screen.c`, and changes the expected results of 4 tmux tests. Keep it out of the word-wrapping fork unless upstream agrees.

- Send upstream the fix on branch `fix-wrapped-edge-space` in `~/oss/tmux`, with its regression test. In plain tmux, vi copy mode sticks on the word before a space in a wrapped line's last column, since `grid_line_length` strips that space. The word-wrapping fork, branch `niqodea`, builds on it.

- Send upstream the fork's commit "Do not unzoom to add or remove a pane that floats over the zoomed pane" (`2f17d066` on branch `niqodea` of `tmux/submodules/tmux`), with its regression test `regress/modal-pane-zoom-keeps-size.sh`. Today a modal pane opened or closed over a zoomed pane resizes the zoomed pane there and back, which moves copy mode in its history. Cherry-pick it onto a branch from upstream master without the OSC 2029 commits, and use the commit's body as the PR's description. Drop it instead if upstream merges GitHub issue 5668, which replaces window-wide zoom with per-pane zoom.

- Stop `install-dotfiles` from moving a submodule that is already checked out. Its `git submodule update --init` checks out the commit `dev` records, so a submodule commit made before the bump in `dev`, like one in claudio, ends up detached. Only a submodule that is not checked out yet needs the update. Then delete the memory `install-dotfiles-resets-submodules` in `~/.claude/projects/-Users-nicodea-personal/memory`.

## Machine

- Install gdb and strace on Debian, to look into a process that hangs or spins while it runs, without adding logs. macOS has lldb with the command line tools, and no strace.

## Ideas

- (maybe) Build a tablet note-taking app that takes the pen in one hand and the keyboard in the other. No app found does this.

- Explore customizing Claude Code's UI.
