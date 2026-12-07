# TODO

Each item says what to do and why: a problem seen today, or the step a goal needs. Delete an item once done.

## claudio

### Before going public

- Review claudio's commits `3969e90` to `a6b83bb` (submodule bumps `bb6dda4` to `95b624e` here, about 2,500 lines) and remove the complexity they added. Why: they started as Ctrl+Q queueing and grew into a chain of fixes, each with its own contract checks. `1615be8` already removed send now.

- Handle the heartbeat Claude Code 2.1.323+ sends every 30 seconds while hooks run in `claude -p`, by showing on the label row that a hook runs. Why: claudio shows it as an unknown message. Its shape is undocumented, so capture one first, with a hook that sleeps over 30 seconds.

- Show the sign-in expiry warning (`Warning: this sign-in ends between <date> and <date>`) as a notice with `claude auth login`. Why: claudio shows every line of Claude Code's error output as a red failure. First check whether stream mode sends it on stderr or as a message.

- Test claudio in kitty, Alacritty, WezTerm, iTerm2 and GNOME Terminal, above all resizing the input box, and list the ones that work in the README. Why: the README says it is tested only in tmux.

- Decide how to show tabs, like less's `-x`, bat's `--tabs` or vim's `tabstop`. Why: claudio shows a tab as one space, which flattens tab indentation, as in Go or Makefiles.

- Release 0.1.0 as v0.1.0-rc.1 was: in one commit, set the version and make the README install with `curl --proto '=https' --tlsv1.2 -LsSf https://github.com/niqodea/claudio/releases/latest/download/claudio-installer.sh | sh` (works only once a non-pre-release exists), then push `v0.1.0`.

- Publish 0.1.0 to crates.io: check the name is free, drop `publish = false`, and keep `fake-claude` and `pty-relay` from installing.

- Survey which interactive Claude Code features people use most, and which claudio covers, like `/btw`, `/loop`, `/tasks`, `/goal`, `/rewind`, `/fork`, `/diff`, `/context`. Why: it shows which gaps matter before going public.

- Offer claudio through Homebrew, with a cargo-dist tap. Why: it is how most macOS users install command-line tools.

### Watch

- The bare-mode TODO in `src/claude_code.rs`: Claude Code will make `--bare` the default for `-p`, and bare mode ignores the subscription login, so claudio will need to turn it off.

- The note on `Setup::Hermetic` in `src/contract.rs`: hermetic checks use Claude Code's default flags, while sessions get the flags Anthropic serves, so they can differ without a new version.

### Later

- Refuse a command Claude Code lacks, like `:mode auto`, on the command line, checked against the session's own command list. Why: Claude Code passes an unknown command to Claude as a message, which costs a turn.

- Test a request withdrawn by the real Claude Code, through Remote Control. Why: only `fake-claude` has withdrawn one (`FAKE_WITHDRAW`). First check that Remote Control reaches `claude -p`.

- Redesign the full view (Ctrl+O) as a whole: each call and result, subagent calls and reports, and whether tags earn their place. Why: it grew line by line.

- Make SendMessage lines name their target, a subagent by its tag. Why: claudio shows any target but a known subagent id as written, and Claude Code renames and frees names, so a name does not say which subagent it reaches. The SDK reports no given name; issue https://github.com/anthropics/claude-code/issues/100198 points to an undocumented `subagents/agent-<id>.meta.json`.

- Make vi motions treat a letter and its combining accents as one character, as vim does. Why: `l` or `e` can stop on the accent alone, as in pasted macOS file names.

- Split `src/input_line.rs`, `src/protocol.rs` and `src/vi.rs` into modules by concern. Why: each is 2,300 to 2,500 lines.

- Commit a generator for the README's animated session picture, with a test that fails when the SVG differs from its output. Why: the picture is made by hand from temporary directories (`~/personal/.@nicodea/claudio-svg`), so it falls behind claudio's look.

- Ask Anthropic to add the fetch time to the `get_usage` answer, as `/usage` shows. Why: claudio reads it from Claude Code's config file instead.

- Show Claude Code's plugin load errors (`init.plugin_errors`, 2.1.323+). Why: a broken plugin otherwise fails silently.

- List background tasks in the status view (Ctrl+S), with Ctrl+K to stop one. Why: interactive Claude Code lets you see and stop them, while claudio's label row only counts them.

- Give more tools' results their own form from `tool_use_result`, like an edit's diff or a command's exit code (`sdk-tools.d.ts`). Why: an edit's diff is the main thing to check in a coding session, and claudio shows only a text line.

- Draw the question view below the conversation. Why: today the questions hide the context that led to them.

- Keep inline code whole when prose wraps at spaces, which likely needs a mark next to OSC 2029. Why: code broken across lines reads as two pieces of code.

- Bound `Work::subagents`. Why: it keeps about 100 bytes per ended subagent, so it grows for the whole session.

- Drop bold from code if bold gets crowded. Why: bold code competes with bold prose for attention.

- Ring the terminal bell when a turn ends or a request waits. Why: otherwise you only notice either by looking at the pane.

- Jump between user messages in the full view with less tags. On hold: less 581 counts `t` and `T` from the last tag, not the line in view.

## Claude setup

- Compare `claudio-lean` with `claudio` (`claude/research.md`, Freehand). M-; starts `claudio-ab`, which picks one at random per session. After a few weeks of sessions from 5 December on, have the miner compare corrections and tokens per session by mode, above all on the three rules lean mode drops: minimal changes, no defensive code, and comments only for a non-obvious why.
  - If lean mode stays, trim Bash's description with tweakcc (https://github.com/Piebald-AI/tweakcc), and revise the notes in `claude/research.md` that assume Claude Code's default prompt.

- Test the rules review (`claude/review`) on toy tasks before adding a rule, starting with writing plainly: Claude does each task with no rules loaded, the review checks the diffs, and you grade the same comments blind. Grade the diffs with Sonnet too. Why: a rule enters only once a test shows it helps (`claude/research.md`), and Sonnet costs less, so it replaces Opus if it agrees with your grades about as well.

- Give each Claude loop its own interval, like `claude/loop/bodies/inbox.interval`. Why: every loop shares one 30-minute pace, so a loop that should run more or less often can't.

- Install gdb and strace on Debian. Why: without them, a hung or spinning process can only be inspected by adding logs.

## CLIs and approval

- Make slack, discord and outlook work on Debian, with tokens in pass instead of the macOS Keychain; outlook also writes its refresh token back. Why: they read the macOS Keychain, so they fail on Debian.

- Make approval and ports work outside a project. Why: both fail without `DOTDEV_PROJECT`, so the inbox loop has to pass `DOTDEV_PROJECT=claude` to post.

- Make approval wait for an action to end. Why: it polls every 10 ms and stops any action after 60 seconds.

- Add `--json` to the reading commands of slack, discord and outlook, printing the raw API response. Why: the text drops bot embeds, attachments, attendees and link URLs, which Claude can't recover.

- Write a `keys` CLI that runs a command with named API keys from pass or 1Password, like `keys run dev livekit -- <command>`, never printing them; first check what `op run` lacks. Why: keys in `.env` files can reach the terminal and Claude's transcripts.

- Add a Linear CLI to read the backlog. Why: Claude can't see your work backlog today.

- Give `,claude-approval` a `status` command. Why: the person approving has no view of past decisions; only Claude has the approval-status skill.

- Decide whether `claude/install-bin` installs the CLIs or each CLI describes its own install. Why: the question grows with every new CLI.

- Move the commands no person types from `~/.local/bin` to `~/.local/libexec`. Why: they clutter tab completion and `~/.local/bin` with commands meant only for Claude and scripts.

## tmux

- Open an issue on tmux pushing the top of the screen into the scrollback when a narrower pane rewraps lines, even with empty rows below the cursor (`screen_resize_y`). Why: it leaves copies of claudio's label row (`tests/resize.rs`) and of wide prompts in the scrollback. The fix in `screen_resize_cursor` changes 4 tmux tests; keep it out of the fork unless upstream agrees.

- Send upstream branch `fix-wrapped-edge-space` in `~/oss/tmux`, with its test. Why: vi copy mode sticks on the word before a space in a wrapped line's last column. The fork builds on it.

- Send upstream the fork's `2f17d066` ("Do not unzoom to add or remove a pane that floats over the zoomed pane") with `regress/modal-pane-zoom-keeps-size.sh`, cherry-picked onto upstream master without the OSC 2029 commits. Why: a modal pane over a zoomed pane resizes it there and back, which moves copy mode. Drop it if upstream merges issue 5668, per-pane zoom.

- Stop `install-dotfiles` from moving submodules already checked out; only new ones need `git submodule update --init`. Why: it detached a claudio commit made before the bump in `dev` on 2026-12-05.

## Ideas

- (maybe) Build a tablet note-taking app that takes the pen in one hand and the keyboard in the other.
- Explore customizing Claude Code's UI.
