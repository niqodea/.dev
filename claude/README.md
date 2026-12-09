# Claude

Module for [Claude Code](https://claude.com/claude-code), an AI coding agent that runs in the terminal.

## Concepts

### Claude pane

Claude runs in a tmux [special pane](../tmux/README.md#special-panes) of type `claude`, started in the session's start directory.

### Waiting status

Claude reports through hooks whether it is working or waiting for us, and stores the answer in the pane's `@status` option, just as zsh does for its own panes.
Only the Claude we open in tmux gets these hooks, through the settings file passed with `--settings`, so a Claude started anywhere else leaves tmux alone.

Claude Code fires no hook when we answer a permission prompt, so a mod passed with `--plugin-dir` reports Claude as working again when the call it asked about starts, which it learns from the call's row in the transcript redrawing as running.

A Claude that ends its turn while work it started still runs in the background, like a shell or a subagent, counts as working, since Claude Code wakes it when that work ends.
This assumes Claude starts no daemon in the background, since nothing tells a shell Claude waits on from one that runs forever: services run detached from Claude's shell, for example through process-compose.
A Claude that starts one anyway shows as working until the daemon exits.

The status bar shows the key that reaches a waiting Claude: ; for the Claude in this session, w for the one on its [workstation](../tmux/README.md#workstation), ' for a Claude in another session.
When both Claudes of this session wait, it shows ;.
M-' lists the waiting Claudes in a popup and moves to the one we pick, a Claude on a workstation shown as its session followed by `[w]`.
Picking it moves to the workstation pane, as we left it.

The workstation pane mirrors since when the Claude of its session on the workstation waits, and the hooks signal the mirror whenever they change `@status`.
A Claude pane killed from outside Claude signals nothing, so the workstation pane shows it waiting until another Claude there signals.

### Approval

Claude only reads.
A CLI that changes something asks for the change instead of making it, and we decide.
It asks with `submit <action> <arguments>`, where `<arguments>` is a JSON object from each argument's name to its value.

Approval has two sides, each a program of its own:

- Claude's side, `~/.local/libexec/claude-approval-request`, off `PATH`: `submit` queues a request or runs it, and `status` prints what waits and what was decided, for the `approval-status` skill.
- Our side, `,claude-approval`: `answer` opens the screen that approves or refuses what waits, and `count` prints how many requests wait, for tmux.

A CLI installs the changes it can ask for under `~/.config/approval/clis/<cli>/`:

- `submit`: a link to `claude-approval-request`, which takes the CLI from the folder the link is in, so a CLI can only ask for its own actions.
- `describe`: an executable, not on `PATH`, run when the request is submitted, with the action's name, and the arguments as a JSON object on its standard input.
  It checks the arguments, fails with the reason for a name it does not know, one it misses, or a value it cannot use, and prints a JSON object like `{"title": "Post a message", "fields": {"To": "@alice", "Text": "Released v1.2.0"}}`: what the request does, and what it acts on, each value under a label, looking up what the arguments only name by ID, like a channel's name.
  A request it fails on is not queued.
- `action`: an executable, not on `PATH`, run the same way once the request is approved, by us or by `auto-approved.json`.
  It checks the arguments again, and what can change while the request waits, like whether someone replied in the thread meanwhile.
  It makes the change, exits with 0 when it succeeded and prints the reason to stderr when not.
- `describe` and `action` can be the CLI itself under other names, so the CLI and its changes share their code, and the arguments are read by the same function, while Claude is told only of the CLI.
  The arguments are only what the action needs. We read the description, which comes from those same arguments, and `a` in `,claude-approval answer` shows the arguments, which are exactly what the action gets.
- `auto-approved.json`: the requests that run without asking, as a list of rules like `{"action": "post-message", "arguments": {"channel": "C0123456789"}}`.
  A rule matches a request for its action that has each of its arguments, with the same value.
  Rules have no patterns and no negation: a condition that needs more becomes an argument, or an action that checks it.

Any other request waits until we decide on it, in the queue of the project the shell is in: `<atdir>/approval` at the project's root, so it moves with the project.
Only `,claude-approval answer` decides, in any terminal, and it shows a request as soon as it is queued.
In tmux, M-y opens it on the session's project in an `approval` [special pane](../tmux/README.md#special-panes) when a request waits, or moves to it if it is already open.
After a queue changes, `~/.config/approval/on-change <project>` runs if it is installed, and keeps the count in the project's tmux session, so the status line shows `y` as soon as a request waits.
An action runs with only `PATH` and `HOME`, and is stopped, with every process it started, after a time limit.

This steers how Claude works, and protects nothing: Claude's shell has the same logins the actions use.

### CLIs

`clis/` holds the CLIs we write for Claude, like `slack`, one folder each with its own README.
Each one is installed as a Claude Code skill, with the CLI as the skill's `command`, and never on `PATH`, since Claude is the one that runs them.
`install-bin` installs every folder there by what it holds: a `core` also as the `describe` and `action` of [approval](#approval), and otherwise a `command`, so a new CLI needs no change to it.

Each CLI is shaped so that Claude has the least to work out, as "Shape each CLI so Claude has the least to work out" in [`research.md`](research.md) explains: commands around tasks, names instead of IDs, one way to do each thing, lists that say on stderr what their bound left out, and errors that say what to do next.
An action that several CLIs offer works the same way in each, like `download` in `slack` and `outlook`, and a CLI differs only where its service makes it, like the handle a file goes by.

We write CLIs rather than MCP servers, because Claude can filter a CLI's output, save it to a file, and combine it with other commands, and our approval flow runs on commands.
The cost is that a CLI's output goes through the shell, where Claude can pipe it into `grep` and throw away its standard error, so that a failure reads like an empty result.
An MCP tool returns its result and its errors to Claude in one piece, so it does not have this risk.

### Review

`/rules-review` reviews a change against our rules after Claude writes it, when we ask for it, as [`review/`](review/README.md) describes.

### Loops

`,claude-loop <name>` starts Claude on a loop of tasks it repeats every 30 minutes, as [`loop/`](loop/README.md) describes.
