# TODO

Each item says what to do and why: a problem seen today, or the step a goal needs. Delete an item once done.
Items go by priority, highest first, so the next one to do is the top one. Add a new item where it ranks.

## Release claudio 0.1.0

- claudio: Record a decision for every command of the pinned Claude Code: a table in claudio says, for each, that it works through `:`, that claudio has its own key or command for it, that it is not needed and why, or that it is a gap. A script run on each Claude Code bump saves the pinned version's commands: those its answer to `initialize` lists, and those of https://code.claude.com/docs/en/commands.md that it refuses with "isn't available in this environment" when run with `-p`, a fake API key and an empty config directory, so the check costs nothing. A unit test fails while a saved command has no row in the table. Reword the line of docs/design.md that leaves out checks needing a list of Claude Code's commands, since the pinned version keeps the list from going stale unnoticed. Why: it shows the gaps that matter, as the count of gap rows, and a bump that adds a command fails until someone decides about it. The docs describe only the latest version, so they give only the names to ask about; https://github.com/anthropics/claude-code/issues/20101, closed as not planned on 2026-02-28, asked for versioned docs, which would give the names of the pinned version.
- claudio: Add `:plan`, which switches plan mode as Claude Code's `/plan` does, by sending the control request `set_permission_mode`, first checking that it works from claudio, and reword the line of docs/design.md that leaves out a key for the permission mode, since switching it within a session is a real need. Why: guides on Claude Code list plan mode among its most used features, Claude Code refuses `/plan` in `-p`, and claudio already shows the plan to approve; it is the cheapest of the three gaps, and a `:` command keeps it out of the chords of a TUI. Sources: https://replicas.dev/resources/claude-code-commands (tried each command in `claude -p`, on 2.1.335), https://excellentprompts.substack.com/p/claude-code-slash-commands, https://prostdev.com/post/claude-code-slash-commands/, https://www.claudecodeclub.ai/blog/claude-code-slash-commands-you-use-every-day.
- claudio: Add `:btw`, a side question that stays out of the conversation, as Claude Code's `/btw` is, first checking that the control request `side_question` works from claudio. Why: guides list it among the most used commands, and Claude Code refuses it in `-p`. Sources: https://replicas.dev/resources/claude-code-commands (tried each command in `claude -p`, on 2.1.335), https://excellentprompts.substack.com/p/claude-code-slash-commands, https://prostdev.com/post/claude-code-slash-commands/, https://www.claudecodeclub.ai/blog/claude-code-slash-commands-you-use-every-day.
- claudio: Add `:rewind`, which rewinds the code and the conversation to an earlier message picked in claudio's picker, as Claude Code's `/rewind` does, first checking that the control request `rewind_files` and the option `resumeSessionAt` work from claudio. Why: guides list it among the most used commands, as the way to recover from a wrong turn, and Claude Code refuses it in `-p`. Sources: https://replicas.dev/resources/claude-code-commands (tried each command in `claude -p`, on 2.1.335), https://excellentprompts.substack.com/p/claude-code-slash-commands, https://prostdev.com/post/claude-code-slash-commands/, https://www.claudecodeclub.ai/blog/claude-code-slash-commands-you-use-every-day.
- claudio: Release 0.1.0 as v0.1.0-rc.1 was: in one commit, set the version and make the README install with `curl --proto '=https' --tlsv1.2 -LsSf https://github.com/niqodea/claudio/releases/latest/download/claudio-installer.sh | sh` (works only once a non-pre-release exists), then push `v0.1.0`.
- claudio: Publish 0.1.0 to crates.io: check the name is free, drop `publish = false`, and keep `fake-claude` and `pty-relay` from installing.
- claudio: Offer claudio through Homebrew, with a cargo-dist tap. Why: it is how most macOS users install command-line tools.

## Other

- approval: Decide how to handle an approval request whose target changed while it waited, such as an action that writes only if the target still has the version the CLI read when Claude ran it. Why: approving such a request can overwrite changes the person deciding never saw, and today each `action` checks again only some of what can change.
- setup: Stop `install-dotfiles` from moving submodules already checked out; only new ones need `git submodule update --init`. Why: it detached a claudio commit made before the bump in `dev` on 2026-12-05.
- claudio: Refuse a command Claude Code lacks, like `:mode auto`, on the command line, checked against the session's own command list. Why: Claude Code passes an unknown command to Claude as a message, which costs a turn.
- claudio: Ring the terminal bell when a turn ends or a request waits. Why: otherwise you only notice either by looking at the pane.
- approval: Make approval wait for an action to end. Why: it polls every 10 ms and stops any action after 60 seconds.
- claudio: Show Claude Code's plugin load errors (`init.plugin_errors`, 2.1.323+). Why: a broken plugin otherwise fails silently.
- claudio: Give more tools' results their own form from `tool_use_result`, like an edit's diff or a command's exit code (`sdk-tools.d.ts`). Why: an edit's diff is the main thing to check in a coding session, and claudio shows only a text line.
- setup: Compare `claudio-lean` with `claudio` (`claude/research.md`, Freehand). M-; starts `claudio-ab`, which picks one at random per session. After a few weeks of sessions from 5 December on, have the miner compare corrections and tokens per session by mode, above all on the three rules lean mode drops: minimal changes, no defensive code, and comments only for a non-obvious why.
  - If lean mode stays, trim Bash's description with tweakcc (https://github.com/Piebald-AI/tweakcc), and revise the notes in `claude/research.md` that assume Claude Code's default prompt.
- approval: Make approval and ports work outside a project. Why: both fail without `DOTDEV_PROJECT`, so the inbox loop has to pass `DOTDEV_PROJECT=claude` to post.
- claudio: Draw the question view below the conversation. Why: today the questions hide the context that led to them.
- CLIs: Write a `keys` CLI that runs a command with named API keys from pass or 1Password, like `keys run dev livekit -- <command>`, never printing them; first check what `op run` lacks. Why: keys in `.env` files can reach the terminal and Claude's transcripts.
- claudio: List background tasks in the status view (Ctrl+S), with Ctrl+K to stop one. Why: interactive Claude Code lets you see and stop them, while claudio's label row only counts them.
- CLIs: Add `--json` to the reading commands of slack, discord and outlook, printing the raw API response. Why: the text drops bot embeds, attachments, attendees and link URLs, which Claude can't recover.
- approval: Give `,claude-approval` a `status` command. Why: the person approving has no view of past decisions; only Claude has the approval-status skill.
- setup: Give each Claude loop its own interval, like `claude/loop/bodies/inbox.interval`. Why: every loop shares one 30-minute pace, so a loop that should run more or less often can't.
- claudio: Bound `Work::subagents`. Why: it keeps about 100 bytes per ended subagent, so it grows for the whole session.
- claudio: Keep inline code whole when prose wraps at spaces, which likely needs a mark next to OSC 2029. Why: code broken across lines reads as two pieces of code.
- claudio: Make SendMessage lines name their target, a subagent by its tag. Why: claudio shows any target but a known subagent id as written, and Claude Code renames and frees names, so a name does not say which subagent it reaches. The SDK reports no given name; issue https://github.com/anthropics/claude-code/issues/100198 points to an undocumented `subagents/agent-<id>.meta.json`.
- tmux: Send upstream branch `fix-wrapped-edge-space` in `~/oss/tmux`, with its test. Why: vi copy mode sticks on the word before a space in a wrapped line's last column. The fork builds on it.
- tmux: Send upstream the fork's `2f17d066` ("Do not unzoom to add or remove a pane that floats over the zoomed pane") with `regress/modal-pane-zoom-keeps-size.sh`, cherry-picked onto upstream master without the OSC 2029 commits. Why: a modal pane over a zoomed pane resizes it there and back, which moves copy mode. Drop it if upstream merges issue 5668, per-pane zoom.
- claudio: Redesign the full view (Ctrl+O) as a whole: each call and result, subagent calls and reports, and whether tags earn their place. Why: it grew line by line.
- claudio: Split `src/input_line.rs`, `src/protocol.rs` and `src/vi.rs` into modules by concern. Why: each is 2,300 to 2,500 lines.
- claudio: Commit a generator for the README's animated session picture, with a test that fails when the SVG differs from its output. Why: the picture is made by hand from temporary directories (`~/personal/.@nicodea/claudio-svg`), so it falls behind claudio's look.
- claudio: Test a request withdrawn by the real Claude Code, through Remote Control. Why: only `fake-claude` has withdrawn one (`FAKE_WITHDRAW`). First check that Remote Control reaches `claude -p`.
- CLIs: Make slack, discord and outlook work on Debian, with tokens in pass instead of the macOS Keychain; outlook also writes its refresh token back. Why: they read the macOS Keychain, so they fail on Debian.
- setup: Install gdb and strace on Debian. Why: without them, a hung or spinning process can only be inspected by adding logs.
- tmux: Open an issue on tmux pushing the top of the screen into the scrollback when a narrower pane rewraps lines, even with empty rows below the cursor (`screen_resize_y`). Why: it leaves copies of claudio's label row (`tests/resize.rs`) and of wide prompts in the scrollback. The fix in `screen_resize_cursor` changes 4 tmux tests; keep it out of the fork unless upstream agrees.
- claudio: Make vi motions treat a letter and its combining accents as one character, as vim does. Why: `l` or `e` can stop on the accent alone, as in pasted macOS file names.
- CLIs: Move the commands no person types from `~/.local/bin` to `~/.local/libexec`. Why: they clutter tab completion and `~/.local/bin` with commands meant only for Claude and scripts.
- claudio: Ask Anthropic to add the fetch time to the `get_usage` answer, as `/usage` shows. Why: claudio reads it from Claude Code's config file instead.
- claudio: Drop bold from code if bold gets crowded. Why: bold code competes with bold prose for attention.
- claudio: Jump between user messages in the full view with less tags. On hold: less 581 counts `t` and `T` from the last tag, not the line in view.

## Watch

Not tasks yet: things that will need work once they change.

- The bare-mode TODO in `src/claude_code.rs`: Claude Code will make `--bare` the default for `-p`, and bare mode ignores the subscription login, so claudio will need to turn it off.
- The note on `Setup::Hermetic` in `src/contract.rs`: hermetic checks use Claude Code's default flags, while sessions get the flags Anthropic serves, so they can differ without a new version.

## Ideas

- (maybe) claudio: Leave no copy of the label row after a resize in Alacritty: on hearing of a narrower screen, climb as many rows as the live rows take once rewrapped, which counts their colored blank cells, and hold frames while resizes keep coming, since a frame on its way lands on a width it was not drawn for. Why skipped: Alacritty has neither a backspace that climbs nor OSC 133, fish and zsh leave the same copies there, and claudio already warns of them as it starts.
- (maybe) Build a tablet note-taking app that takes the pen in one hand and the keyboard in the other.
- Explore customizing Claude Code's UI.
