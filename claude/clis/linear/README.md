# linear

A read-only Linear CLI for Claude, in one Python file using only the standard library.
It reads the workspace of the person whose API key it has.

## Setup

1. In Linear, go to **Settings → Account → Security & Access**, and under **Personal API keys** create a key with a name such as `Read-only CLI`.
2. Under its permissions, pick **Only select permissions…** and give it **Read** and nothing else. Leave the teams at all teams, or pick the ones Claude may read.
   If the key section is missing, the workspace's admins might have turned off API keys for members.
3. Save the key in the macOS Keychain, once. `security` asks for it when `-w` comes last, which keeps it out of the shell's history:

   ```sh
   security add-generic-password -s linear-cli -a "$USER" -w
   ```

4. Export it in every shell, with this line in your shell profile, like `~/.local.zsh`. Only a shell started afterwards has it, and so does a Claude started from that shell:

   ```sh
   export LINEAR_API_KEY="$(security find-generic-password -s linear-cli -w)"
   ```

The CLI only sends GraphQL queries, never a mutation, and the key only has the Read permission, so nothing run with it can create, edit or comment.

## Use

The module's `install-bin` installs `command` and `SKILL.md` as the `linear` Claude Code skill.
Run `~/.claude/skills/linear/command --help` for the commands.
