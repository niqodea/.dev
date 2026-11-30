# TODO

- (maybe) build a tablet note-taking app that takes the pen in one hand and the keyboard in the other, combining both, since no app found does this

- Explore customizing Claude Code's UI

- Make the CLIs in `claude/clis` work on Debian too: slack, discord and outlook keep their tokens in the macOS Keychain, which pass, from the `utils` module, could replace on both systems. outlook also saves the refresh token it gets back, so it needs pass to write as well as read

- Decide whether `claude/install-bin` should keep installing the CLIs in `claude/clis`, or whether another way fits better, like a step each CLI describes for itself

- Make a warning a field ,claude-approval itself highlights, once two or three CLIs need one, like the replies the slack CLI's `describe` shows when a thread got new ones after the request

- Give `,claude-approval` a `status` too, like Claude's side has, if we want to see what was decided outside the answering screen

- Consider making what needs `DOTDEV_PROJECT` work outside a project too, like in the tmux `~` session:
  - approval: `read_queue_directory` in `claude/approval/src/lib.rs` puts a queue in the project's atdir and fails without a project, and `run_change_hook` skips the status line hook
  - ports: `,get-project-port-range` picks a range from the project's name and fails without a project, and so do `,get-project-port` and `,list-project-listeners`, which call it

- Move the commands no person types from `~/.local/bin` to `~/.local/libexec`, like the `,tmux-*` ones that only tmux key bindings run, as `claude-approval-request` already is

- Give each Claude loop its own interval in a file next to its body, like `claude/loop/bodies/inbox.interval`, once a second loop needs another pace than 30 minutes. `CLAUDE_LOOP_COMMAND` then names only the program, like `claudio`, and `,claude-loop` adds `"/loop <interval>"` itself, since today the interval sits inside the command and so applies to every loop

- tmux: when a narrower pane rewraps lines into more rows, tmux pushes the top of the screen into the scrollback even when empty rows sit below the cursor, while a shorter pane uses those empty rows first (`screen_resize_y`). This leaves copies of claudio's label row in the scrollback (claudio's `tests/resize.rs`), and does the same to wide shell prompts. Open an issue asking the maintainers whether this is intended before writing a fix: a fix, which drops the empty lines below the cursor after the reflow in `screen_resize_cursor` in `screen.c`, changes the expected results of 4 of tmux's tests that pin where a reflow leaves the cursor and content. Keep it out of the word-wrapping fork unless they agree

- tmux: send upstream the fix on branch `fix-wrapped-edge-space` in `~/oss/tmux`, with its regression test: in plain tmux, vi copy mode sticks on the word before a space in a wrapped line's last column, since `grid_line_length` strips that space. The word-wrapping fork, branch `niqodea`, builds on it

- tmux: send upstream the fork's commit "Do not unzoom to add or remove a pane that floats over the zoomed pane" (`2f17d066` on branch `niqodea` of `tmux/submodules/tmux`), with its regression test `regress/modal-pane-zoom-keeps-size.sh`: a modal pane opened or closed over a zoomed pane resizes the zoomed pane there and back, which moves copy mode in its history. Cherry-pick it onto a branch from upstream master, apart from the OSC 2029 commits, and use the commit's body as the PR's description. Drop the commit instead if upstream merges GitHub issue 5668, which replaces window-wide zoom with per-pane zoom

- Replace logic that guesses a time with waiting for the event it depends on:
  - approval: polls every 10 ms whether an action ended, and stops it after 60 s

- Install a debugger and a system call tracer, gdb and strace on Debian, so a process that hangs or spins can be looked into while it runs, without adding a log to its code. macOS has lldb with the command line tools, and no strace

## claudio

### Before going public

- Keep the TODO on bare mode in claudio's `src/claude_code.rs` in view: Claude Code's docs say `--bare` will become the default for `-p`, and bare mode ignores the subscription login, so the release that does it needs claudio to turn it back off

- Keep the note on server-side flags in claudio's `src/contract.rs`, on `Setup::Hermetic`, in view: the hermetic checks run on Claude Code's default flags, so a user's session, which gets the flags Anthropic serves, can differ with no new version of Claude Code

- Release claudio 0.1.0 as the test release v0.1.0-rc.1 was released: in one commit, set the version to 0.1.0 and make the README install claudio with the one-line script, `curl --proto '=https' --tlsv1.2 -LsSf https://github.com/niqodea/claudio/releases/latest/download/claudio-installer.sh | sh`, then push the tag `v0.1.0`. The link works only once a release that is not a pre-release exists. The README also tells whoever downloads an archive by hand on macOS to run `xattr -d com.apple.quarantine claudio`, since Gatekeeper kills a browser download of the unsigned binary, and signing it needs a paid Apple Developer account

- Publish claudio to crates.io at 0.1.0: check the name `claudio` is free there, drop `publish = false`, and keep the test programs `fake-claude` and `pty-relay` from installing with it

- Decide how to show tabs. claudio shows a tab as one space, so the cut at 88 columns counts right, but indentation made of tabs, as in Go code or a Makefile, shows flattened. A terminal moves a tab to its next tab stop, every 8 columns by default, so the tab's width depends on its column. less (`-x`), bat (`--tabs`) and vim (`tabstop`) replace a tab with spaces up to the next tab stop. Emoji sequences, like flags, also take different widths in different terminals

- Test claudio in terminals other than tmux, like kitty, Alacritty, WezTerm, iTerm2 and GNOME Terminal, above all how a resize treats the input box, then say in claudio's README which work, in place of its line in "Good to know" that claudio is tested only in tmux and that a resize elsewhere may leave stray copies of the input box

- Handle the heartbeat that Claude Code 2.1.323 and later sends every 30 seconds while hooks run long in `claude -p`, which claudio would show as an unknown message. Its shape is not documented, so see it first with a hook that sleeps over 30 seconds and the debug log, then show on the label row that a hook runs, and add a contract check

- Show the plugin load errors that Claude Code 2.1.323 and later lists in `init.plugin_errors`, which claudio ignores today

- When claudio next moves past Claude Code 2.1.332, check send now against its change to mid-turn messages, which it marks `isSynthetic: true` when relayed rather than typed. claudio pins the stable channel, at 2.1.326 now

- Find out online which features of the interactive Claude Code people use most, and check which of them claudio covers. One it lacks is `/btw`, which seems not to work in print mode (`claude -p`), which claudio runs. Claude Code's changelog shows these in use too: `/loop` and scheduled tasks in `/tasks`, `/goal`, `/rewind`, `/fork`, `/diff`, `/context` and `/help <command>`

### Later

- Offer claudio through Homebrew, which cargo-dist can generate as a formula in a tap repository, like `niqodea/homebrew-tap`

- Make the vi motions treat a letter and the accents written after it, like `e` and U+0301, as one character, as vim does with its composing characters. Such text comes mostly from pastes, like file names from macOS, and today `l` or `e` can stop on the accent alone (`src/vi.rs`, Known differences from vim)

- Split the biggest files, `src/input_line.rs`, `src/protocol.rs` and `src/vi.rs`, of 2,300 to 2,500 lines each, into modules by concern, since a change in any of them means reading much of the file first

- Ask Anthropic to add to the answer to `get_usage` when Claude Code fetched its numbers, which its `/usage` already shows, so claudio can stop reading the copy of the usage in Claude Code's config file

- Consider jumping between the user's messages in the full view with less's tags, which a `/` search leaves alone: claudio notes the full view's line of each message it shows, writes a ctags file of them, newest first after a tag where the view opens, and starts less with `-T <file> -t <tag>`, so `t` goes back a message and `T` forward. Tried with less 581: `t` and `T` count from the last tag jumped to, not from the line in view, so after a scroll or a search the next jump can surprise; that limit is why it waits

- Ring the terminal's bell, ASCII 7, when Claude's turn ends and when a request starts waiting, if someone asks for it. The bell takes nothing from the user: tmux marks the window in its status bar with `monitor-bell`, and `bell-action` decides whether the window in view rings too, so claudio rings always and leaves the rest to the terminal. The turn ends where `Output::note_state` goes back to `Status::Idle`, and a request arrives as `Event::Ask` in `read_claude`; a flag in `Output` that the input loop takes and writes, next to `take_text`, rings once for requests that arrive together

- Commit a generator of the README's picture of a session, so it follows claudio's look as it changes. Today the SVG is written from rows typed by hand, by a script outside the repo (`~/.cache/claudio-svg/gen.py`), with the styles copied from a capture of claudio in tmux. The generator would run claudio against `fake-claude` in tmux, with an answer of the fake's for the README's example, capture the pane with its colors (`tmux capture-pane -p -e -N`), and write each run of text pinned to its column, as the script does. A test could then fail when the committed SVG differs from what the generator writes

- Consider drawing the question view below the conversation, growing the bottom of the terminal, instead of on the alternate screen, so the conversation that led to the questions stays in view

- Reconsider setting code in bold. Bold otherwise means what to read first, like headings, tool names and the option under the cursor, while code in bold means literal text, as in man pages. Backticks tell code from strong text, so it works for now, but it is the first use to change if bold gets crowded

- List the background tasks in the status view (Ctrl+S), each with the tag of the call that started it and its description, since the label row only counts them (`B<n>`), and let Ctrl+K there stop the one selected, once it is clear how the status view takes keys

- Bound the list of subagents (`Work::subagents` in `src/work.rs`), which grows by about 100 bytes for each subagent of a session, since claudio keeps an ended one so that its tag names it again if Claude resumes it. Claude Code forgets an ended subagent some time after its end and loads it back from its transcript on disk on a resume, which claudio cannot read

- Name a subagent by its tag when Claude messages it by name. Today the line shows the name as written, since Claude Code renames a subagent whose name a running one holds, like `reviewer-2`, and frees a name only some time after its holder ends, so claudio cannot tell which subagent a name reaches. The SDK's types report the given name nowhere, neither `AgentOutput` in `sdk-tools.d.ts` nor `SDKTaskStartedMessage` in `sdk.d.ts`, and no issue asks for it. A lead: <https://github.com/anthropics/claude-code/issues/100198> says Claude Code writes a subagent's display name to `subagents/agent-<id>.meta.json` beside the transcript, which is undocumented, and may hold the description rather than the given name: check it before relying on it, or ask upstream on that issue

- Look into what SendMessage reaches and make its line unsurprising. Besides subagents, Claude Code sends it to the main agent, teammates and other Claude sessions on the machine or in the cloud, and claudio shows any target but a known subagent's id as written

- Design the full view (Ctrl+O) as a whole, which grew line by line and was never laid out: what it holds for each call and result, how a subagent's calls (`#01#03`) and report read in it, and whether its tags are worth keeping

- Consider keeping inline code in prose whole when the terminal wraps at spaces, as if it were one word, since a break at a space inside it splits one piece of code into what reads as two. Inline code too long for a row would wrap at the edge, as code blocks do, for the reason claudio's `src/markdown.rs` gives on `prose_wrap`. The terminal needs a way to be told which spaces it must not break at: a no-break space, U+00A0, would do it, but copies as a different character, so it likely takes a mark of its own, next to `OSC 2029`

- Queue a message unless a task runs that can move to the background, so Claude reads each message as soon as that loses nothing. Today Enter while Claude works sends at once with a send-now interrupt (`send_message` in claudio's `src/session.rs`): a running task moves to the background, which loses nothing, but the interrupt also cuts off a reply Claude is still writing, throws away thinking, and stops the turn during a tool with no task, like Edit, as `SendNow` in `src/protocol.rs` says. The design:
  - While a task runs in the foreground, as `task_started` reports for Bash and subagents, Enter stays as it is: the task moves to the background and Claude reads the message at once
  - Otherwise, while Claude thinks, writes, waits on a permission check or runs a tool with no task, Enter sends the message without the interrupt, and it leaves the box. The label row tells the messages that wait in words after what Claude does, like `writing · 2 messages queued`, which show only while messages wait, rather than as a count like `Q2` beside the counts of tasks and subagents, which would show `Q0` nearly always. Ctrl+O shows them at the end of the full view, marked as queued. A row of their own above the label row, like `›› 2 messages queued`, would promise that each moves from the row into the scrollback as Claude reads it, which claudio can only trust Claude Code's order of lines for, so a count promises less and keeps the label row's way of telling
  - When a task starts in the foreground while messages wait, claudio sends send now then, so the task moves to the background and Claude reads them at once. A tool with no task, like Read, ends quickly and the messages reach Claude beside its result, so it needs no interrupt. claudio thus interrupts only to move a task that goes on running
  - A message sent while Claude writes the turn's last reply waits for the turn's end, which gives queueing until the turn ends without a key of its own
  - A queued message is final: no key brings it back to edit
  - A message enters the conversation once Claude Code reports that Claude read it, and leaves the count then

  Seen with Claude Code 2.1.322 against claudio's fake API: a message sent without the interrupt during a tool call waits for the tool, then reaches Claude in the same turn beside the tool's result, under "The user sent a new message while you were working". Claude Code reports each message's state as `command_lifecycle` lines, `queued`, `started` once Claude reads it, and `completed`, which claudio reads as `CommandLifecycle` in `src/protocol.rs` and ignores today; `started` is when to move a message into the conversation. Still to see: that a message sent while Claude writes the turn's last reply starts a turn of its own after it, and whether a message sent during a tool with no task reaches Claude beside its result as it does for Bash. Each of these behaviors needs a check in `src/contract.rs`, as send now has
