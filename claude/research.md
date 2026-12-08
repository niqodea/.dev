# Research

Findings we use to set up Claude Code: each section states a design rule, then the studies behind it. Each study says which models it measured, since a result on older models may not hold for the ones we use.

## How a piece of the setup earns its place

A piece is anything that changes how Claude works: a setting, a permission rule, a hook, a skill, a CLI, or a line of `CLAUDE.md` or the system prompt.

Forms. Fowler's harness engineering calls the pieces that steer Claude before it acts guides, and the pieces that check its work afterwards sensors, each either computational, run by a program, or inferential, judged by a model. We pick among three forms:
- Enforced, by a setting, a permission rule or a hook: it holds every time and costs no context.
- Always loaded, in `CLAUDE.md` or the system prompt: always present, followed most of the time, and every line slightly lowers how well Claude follows the others.
- On demand, as a skill or a CLI: one line of context until Claude loads it, which Claude may fail to do.
Enforce what can be enforced. Of the rest, load always what comes up often or costs much when missed, and the rest on demand.

Warrant. A piece answers a gap we have seen: the same failure in independent sessions, or a job Claude cannot do without a tool. One failure is not enough, unless its result is hard to undo, like a force push, which warrants an enforced guard at once. We add nothing against failures the literature describes but we have not seen, since every instruction costs the others something (see the next section). Before adding an instruction, check that Claude Code's own prompt does not already ask for it.

Authorities. Each source answers its own question:
- Whether a failure happens to us: only our own sessions.
- Which form and wording work: studies on current models, then Anthropic's advice, then practitioners, whose patterns suggest wording but are not evidence.
- How Claude Code behaves: Anthropic's documentation and the installed binary.

Test. To choose between options, including adding nothing, replay questions from past sessions whose answers a record outside them confirms, like git, and grade each option's answers against those keys, with a fresh agent per question and option. Anthropic advises 20 to 50 tasks drawn from real failures, a reference answer for each, a clean environment per trial, several trials since runs vary, reading the transcripts, and an agent close to the one in production.
Ref: https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents

A weaker model can stand in for ours in one direction: what does not help it is unlikely to help ours, since in the Freehand study the structure that helped Sonnet 5.5 cost Opus 5.5. What helps it may still hinder ours, and ours may fail in ways it does not.
Ref: https://arxiv.org/abs/2612.02442

Record. Each piece says, next to it or in this file, which failure it prevents and which sources shaped it. This repository is public, so the record names no session, person or customer, and says nothing of how often or when we met the failure. That evidence stays outside git, with the proposal that brought the piece in and our answer to it.

Removal. A periodic review of past transcripts asks whether each piece still prevents something, at the latest with each new model. For a frequent failure, a few reruns of the prompt that caused it, without the piece, settle it. A rare failure cannot be shown gone that way, since no failure in n runs only bounds its rate below about 3/n, so it is judged on real sessions over time. An enforced guard stays when Claude stops making the mistake, as defense in depth, unless it blocks legitimate work.

Fowler asks for a control once an issue "happens multiple times", and warns against rules that never find out "whether they worked". Osmani traces every line to "a specific thing that went wrong", moves what must always hold into a test, hook or permission, and audits the setup every few weeks, since rules age as models improve. PostHog deletes a line whose failure nobody can name, and keeps each failing prompt as an eval to rerun on every change.
Ref: https://martinfowler.com/articles/harness-engineering.html
Ref: https://addyosmani.com/blog/agent-harness-engineering/
Ref: https://addyosmani.com/blog/audit-your-agent-files/
Ref: https://posthog.com/newsletter/fix-your-agents

## Enforce a behavior with a hook, not one more instruction

Every instruction slightly lowers how well a model follows all the others. In IFScale, the best model followed about 69% of 500 instructions given at once, and every model got worse as instructions were added: reasoning models held up until a threshold and then dropped, large models without reasoning declined steadily, and small models dropped early and then leveled off. Models favor earlier instructions most at 150 to 200 instructions.
Measured on: 20 models, newest Claude Opus 4, Claude Sonnet 4, o3 and Gemini 2.5 Pro (2025).
Ref: https://arxiv.org/abs/2507.11538

Across ten models, accuracy falls as the number of instructions rises, steadily enough that the instruction count alone predicts accuracy on unseen combinations to within about 10%.
Measured on: ten models, newest o3-mini, DeepSeek-R1 and GPT-4o (2025).
Ref: https://arxiv.org/abs/2509.21051

A minimal harness, with one bash tool and a 200-word prompt that describes the runtime and prescribes nothing, beat Claude Code with Opus 5.5 on all five benchmarks, by 7 points on Terminal-Bench 4 at about 30% lower cost. Putting Codex's prescriptive prompt and its 22 tools into that harness cost 2.5 to 3.8 points and 53% to 68% more. That test changed the prompt and the tools together, so it does not isolate the prompt, and it says nothing about hooks. The gain reverses on weaker models: Claude Code beat the minimal harness by 6.7 points with Sonnet 5.5. The tasks end in an automatic checker, not a person, and the authors evaluate their own harness.
Measured on: Claude Opus 5.5, GPT-6-astra and Gemini 4 Carbon, and the weaker Claude Sonnet 5.5, GPT-6 Sol and DeepSeek V4.1 Flash (2026).
Ref: https://arxiv.org/abs/2612.02442

So `dotfiles/.claude%2Fsettings.json` drops from every session what we do not use. The first three settings took the first request of a session from about 77K to about 61K characters:
- `disableClaudeAiConnectors`, `syncClaudeAiSkills` and `syncClaudeAiPlugins` drop the claude.ai connectors and the skills and plugins synced from claude.ai
- `includeGitInstructions: false` drops Claude Code's own instructions for commits and pull requests, which no failure of ours calls for, and the git status at the start of a session, which Claude can read itself
- `skillOverrides` hides from Claude the built-in skills we start ourselves or ask for by name, while `/name` still runs them. Their descriptions ask Claude to load them eagerly, and `claude-api` alone adds about 30K characters to the conversation
Ref: https://code.claude.com/docs/en/settings-reference

`claudio-lean` runs claudio with a prompt of our own in the Freehand style, `dotfiles/.claude%2Fsystem-prompt.md`, and with Bash and only the tools Bash cannot replace:
- Read, to see images and PDFs
- WebSearch, which searches on Anthropic's side
- AskUserQuestion, which claudio shows as questions with options
- Skill, which loads the skills of our CLIs
- Agent, for a subagent with a fresh context, which claudio shows
- TaskStop, to stop a subagent or a background command

Every other tool either does what Bash does or serves a feature we do not use. Two of them cost something: claudio shows a diff for an Edit and only the command for an edit through Bash, and without SendMessage Claude cannot follow up with a subagent that has finished. The prompt says why each tool is there, since no tool's own description says when to pick it over Bash. Each tool keeps Claude Code's own description, which no option replaces.

`claudio-lean` also drops the Explore and Plan subagents, which are preset workflows, and the settings deny `statusline-setup` in both modes, since we never use it. The settings turn off Claude Code's memories (`autoMemoryEnabled: false`) in both modes: Claude wrote them without review and they loaded in every session of their project, while the transcripts hold the same corrections (see "Search past sessions in the raw transcripts").

The lean prompt says nothing about commands that are hard to undo, like `rm` or `git push --force`, because auto mode's classifier reviews every command in both modes, apart from the system prompt, and lean sessions report `permissionMode: auto`. Anthropic measured the classifier letting through 17% of 52 real overeager actions, like deleting branches nobody asked to delete, and blocking 0.4% of 10,000 ordinary tool calls. The classifier does not grade edits through the file-editing tools, and an allow rule like `Bash(git:*)` skips it for every command the rule matches, `git push --force` included. Our settings have no allow rules.
Ref: https://anthropic.com/engineering/claude-code-auto-mode
Ref: https://www.backslash.security/blog/claude-code-auto-mode-catches-a-lot-but-not-everything

## Enforce a tool call in the harness

Models are weak at deciding when to call a tool: they call tools when they should ask a question or say the tools cannot help, and GPT-4o made up a tool call in 26% of the questions where no tool was available.
Measured on: GPT-4o, GPT-4-Turbo and open models like Llama 3 and Qwen 2.5 (2025).
Ref: https://arxiv.org/abs/2504.18851

The problem persists in newer models, though reasoning models decide better.
Measured on: GPT-5, GPT-5.5, Claude Sonnet 4.5, Gemini 3 Flash and o4-mini (2026).
Ref: https://arxiv.org/abs/2606.20661

In small open models, the model's hidden states show that it recognizes when a tool is needed, yet its calls miss the actual need in 27% to 54% of cases, both calling tools it does not need and skipping tools it does.
Measured on: Qwen3 8B and 4B, Llama 3.1 8B and 3.2 3B (2026).
Ref: https://arxiv.org/abs/2605.14038

Claude Code cannot force a tool call: the API's `tool_choice` is not exposed, so a Stop hook that sends Claude back is the way to require one, for example a web search.
Ref: https://code.claude.com/docs/en/hooks

## Shape each CLI so Claude has the least to work out

Our CLIs are used mostly by Claude, so each one leaves its reader as little to work out, remember or decide as the task allows. The Nielsen Norman Group asks designers to "eliminate, or at least minimize, extraneous cognitive load", and Anthropic asks the same of tools for agents, which should "use agent context judiciously". Anthropic's article covers what makes a tool easy for a model to use, and the Command Line Interface Guidelines cover everything else a CLI does, like help, errors and output. Both are advice from practice: Anthropic backs some points with its own evaluations, and the guidelines with none.
Ref: https://www.nngroup.com/articles/minimize-cognitive-load/
Ref: https://www.anthropic.com/engineering/writing-tools-for-agents
Ref: https://clig.dev/

From them, a CLI:
- Has a few commands shaped around tasks, like `unread` in `slack`, instead of one per API call.
- Takes and prints names, like `#general` or `@alice`, turns them into IDs itself, and prints an ID only where a later command needs it. Anthropic found that turning opaque identifiers into meaningful names "significantly improves Claude's precision".
- Has one way to do each thing. An option that only saves typing, like a `--from` next to `search 'from:@alice'`, is left out, and the SKILL.md shows the one way instead. The Shopify CLI guidelines say "don't create shortcuts for flags", and Anthropic finds that agents confuse tools that are "overlapping".
- Offers an option for a fact that Claude could not learn from the output, and fills in that fact itself, like a `--model` option that knows which label the model's pods carry. Anthropic asks to make explicit the context a new team member would miss.
- Returns a list with a natural end, like unread messages, whole, and gives a list without one, like history or search, a default bound. The guidelines make "the default the right thing for most users", and Anthropic bounds output "with sensible default parameter values".
- Says on stderr, before the results, what a bound left out and how to see more. The guidelines send messages to stderr so that "when commands are piped together, these messages are displayed to the user and not fed into the next command", so the note still shows after `| grep`, and Claude Code shows Claude both outputs.
- Fails with what to do next, never with a bare code or a traceback. Anthropic asks errors to "clearly communicate specific and actionable improvements", and the guidelines to "catch errors and rewrite them for humans".
- Suggests a next step only from what it knows, like the people a name could mean or the command that lists the channels, and never guesses with a "did you mean". The guidelines warn that "invalid input doesn't necessarily imply a simple typo", and Claude tends to follow a wrong guess.
- Works like the others where it offers the same action, with the same command name, argument order, checks, output and errors, so Claude can use a CLI it has not run yet without reading its help. The guidelines ask for consistent subcommands, and the Nielsen Norman Group for internal consistency.
- Never waits for input, prints plain text when its output goes to a program or to Claude, with colors only in a terminal, and has a SKILL.md with a short list of examples, which is what Claude reads first.
Ref: https://shopify.github.io/cli/cli-kit/command-guidelines.html
Ref: https://clig.dev/#subcommands
Ref: https://www.nngroup.com/articles/consistency-and-standards/

## Review against named criteria, not "make it better"

Without outside feedback, a model asked to review and correct its own answer rarely improves it, and sometimes makes it worse.
Measured on: GPT-3.5, GPT-4, GPT-4-Turbo and Llama 2 70B (2023).
Ref: https://arxiv.org/pdf/2310.01798

On reasoning models, self-correction methods help on complex tasks but gain little over plain step-by-step reasoning.
Measured on: DeepSeek-R1 and o3-mini (2025).
Ref: https://arxiv.org/abs/2510.16062

For code, when every technique gets the same number of model calls, generating several versions and keeping the one a static analyzer rates best matches or beats having the model refine its own code. So a review pass checks the diff against tests or a linter. Checking it against named rules like ours is our extension of this finding, which the study did not test.
Measured on: Claude Opus 5.5, gpt-oss-120b, Gemma 4, and 13 models in all (2026).
Ref: https://arxiv.org/abs/2610.38977

## Check our rules in a review, and change them by proposal

Our rules are checked by a review after Claude writes, instead of loaded while it works (see "Enforce a behavior with a hook, not one more instruction" for what loading costs). Fowler warns that rules only loaded are never checked, while a review is one of his sensors (see "How a piece of the setup earns its place").

The review finds candidates in several passes and checks them in one more, as uReview does at Uber, and as BitsAI-CR does at ByteDance, where one stage detects breaches of a taxonomy of review rules and a second filters them for precision.
Ref: https://www.uber.com/blog/ureview/
Ref: https://arxiv.org/abs/2501.15134

A check earns its place by what people do with its reports. Google counts an "effective false positive" whenever a developer takes no action on a report, lets developers, not the check's authors, decide what counts as one, and deploys only checks with few of them. BitsAI-CR measures its rules by how many of their comments developers adopt. So a rule leaves the review when the sessions skip most of what it reports.
Ref: https://cacm.acm.org/magazines/2018/4/226371-lessons-from-building-static-analysis-tools-at-google/pdf
Ref: https://arxiv.org/abs/2501.15134

Our answers to a prompt in the middle of work say little about whether a report is right: Claude Code users approve 93% of permission prompts, which Anthropic calls approval fatigue, where "people stop paying close attention to what they're approving". So the session's Claude decides on each report, and we judge the rules only when we set out to, on proposals that quote their evidence.
Ref: https://www.anthropic.com/engineering/claude-code-auto-mode

Anthropic pairs automated checks with "periodic human review for calibration" and suggests reading sampled transcripts every week. Our audit is that review: it reads what the sessions fixed and skipped, and checks a sample by hand, at the latest with each new model.
Ref: https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents

## State the trade-off, not the virtue

A single prompt asking for high-quality code raises the issues a static analyzer finds, and barely changes complexity or quality scores.
Measured on: Claude Opus 5.5, gpt-oss-120b, Gemma 4, and 13 models in all (2026).
Ref: https://arxiv.org/abs/2610.38977

Asking the model to act as a developer who follows best practices gave a small quality gain and slightly lower correctness.
Measured on: GPT-4o, Llama 3 70B and Mistral 22B (2024).
Ref: https://arxiv.org/abs/2412.20545

Personas in the system prompt give no consistent gain, and which persona helps is largely random.
Measured on: open models up to Llama 3 70B and Qwen 2.5 72B (2024), and GPT-4o, o3-mini, o4-mini and Gemini 2.5 Flash (2025).
Ref: https://arxiv.org/abs/2311.10054
Ref: https://arxiv.org/abs/2512.05858

Anthropic advises being explicit about what you want beyond the task, and saying why. A line is worth adding when it settles a choice Claude would otherwise make differently, like less code over more configurability.
Ref: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices

Claude Code's default system prompt already asks for minimal changes, no defensive code for cases that cannot happen, and comments only for a non-obvious why, so repeating those adds nothing. An output style drops these coding instructions unless it sets `keep-coding-instructions`, as the built-in Concise style does.
Ref: https://code.claude.com/docs/en/output-styles

Claude breaks lines of the system prompt too, so repeating one is unlikely to help where the original did not. The corrections miner found Claude breaking these lines of Claude Code 2.1.331's prompt from October to December 2026:
- "Don't add features, refactor, or introduce abstractions beyond what the task requires", in 3 sessions
- "For actions that are hard to reverse or outward-facing, confirm first", in 4 sessions

Before adding an instruction, search the installed prompt for it with `strings ~/.local/share/claude/versions/<version> | grep '<phrase>'`, and for a behavior the prompt already asks for, prefer a hook or a permission rule.

## Let a command block up to the cache lifetime

A short fixed timeout on commands makes an agent poll. mini-swe-agent's 30-second limit cut off 38 of 63 Terminal-Bench 4 tasks, and it scored 3.4 points lower at 35% more cost than a bash-only loop where the model sets each command's timeout, from 1 second to 24 hours. mini-swe-agent also follows a six-step checklist, so the two causes are not separated.
Measured on: GPT-6-astra (2026).
Ref: https://arxiv.org/abs/2612.02442

Claude Code stops a command after 2 minutes unless Claude sets a timeout, and after 10 minutes at most, so a longer job becomes a background run that Claude polls. `dotfiles/.claude%2Fsettings.json` raises the maximum, `BASH_MAX_TIMEOUT_MS`, to 1 hour, because that is the prompt cache's lifetime for the main conversation on a subscription within its plan's usage. Claude Code sends no request while a command blocks, so a command that outlasts the cache makes the next request write the whole context again, at twice the input price for a one-hour entry, while up to an hour blocking costs nothing extra. Subagents get a five-minute cache, and so does the main conversation once it draws on usage credits, so there a block past five minutes costs one such rewrite. A maximum above 2 hours would also become the time limit for background commands in unattended sessions. The default stays at 2 minutes, as in the paper's harness, since it applies only when Claude sets no timeout, and a longer one only makes a hung command block longer.
Ref: https://code.claude.com/docs/en/prompt-caching
Ref: https://code.claude.com/docs/en/env-vars

## Search past sessions in the raw transcripts

With memories off, the transcripts in `~/.claude/projects` are the only record of past sessions. Claude searches them with rg and jq, and no index or instruction is added until a session shows it failing to find something there. `cleanupPeriodDays` keeps them for 100 years instead of the default 30 days.

Anthropic describes Claude Code finding context "just-in-time" with glob and grep, "bypassing the issues of stale indexing", at the cost that "runtime exploration is slower than retrieving pre-computed data". "The bitter lesson for agent memory" found search over raw logs as good as memory systems that extract facts.
Ref: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
Ref: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory

We tested this as described under "Test", on 11 questions, against two indexes of the transcripts, clio and claude-session-search. All three methods answered 10 of them alike: 7 correctly, and 3 whose answer the transcripts lack by saying so, with no invented answer. On the 11th, only raw search found the answer, in a `tool-results/*.txt` file where Claude Code saves long tool output and neither index reads. The indexes gave up sooner on questions with no answer, after 1 to 3 minutes instead of 4 to 7. Testing on Sonnet suffices here: an index that does not help Sonnet is unlikely to help Opus, and the unread file stays unread for any model.
Measured on: Claude Sonnet 5.5, one run per question and method, December 2026.
Ref: https://github.com/linhn0617/clio
Ref: https://pypi.org/project/claude-session-search/

## Do not push thoroughness on newer models

Anthropic advises removing prompts that push for thoroughness or for more tool use, because newer Claude models are more proactive and overdo what such prompts ask, and names over-verification as a behavior that changed in Opus 5. Anthropic states this as observed behavior, without a published measurement.
Ref: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices

## Debug with the fastest check that shows the failure

Claude Code 2.1.331's system prompt says nothing about how to debug, and in our sessions Claude often confirms each small step with slow, broad checks instead of a short loop that tests the key hypothesis early. In November 2026, while it rebuilt a tmux fork with sanitizers to confirm each step of a crash, one temporary dump of both layouts found the cause in a single run. This matches the over-verification Anthropic reports in newer models (see "Do not push thoroughness on newer models"), so `dotfiles/.claude%2Fskills%2Fdiagnose-bug/SKILL.md` asks for less verification while exploring, not more. Being a skill, it costs one line of context outside debugging.

Anthropic advises having Claude reproduce a bug as a check it can run, and turning manual checks into skills so Claude closes its own feedback loop. Matt Pocock's diagnosing-bugs skill puts building a fast loop first ("This is the skill. Everything else is mechanical."), and the `[DEBUG-<id>]` tag for temporary logs comes from it. We left out its gates, which stop Claude until a loop exists and show the user its hypotheses before testing them. Neither source publishes a measurement, and no study we found measures whether such an instruction changes how agents debug.
Ref: https://code.claude.com/docs/en/best-practices
Ref: https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills
Ref: https://github.com/mattpocock/skills/blob/main/skills/engineering/diagnosing-bugs/SKILL.md

## Keep sessions short and answers lean

Across 15 models, accuracy fell by about 39% on average when the same task was spread over several turns instead of given in one. Most of the loss is unreliability, not lost ability: a model that commits to an assumption early does not recover from it, and long answers that carry extra assumptions make it worse. So start a new session for an unrelated task, and rewind or restart when one goes wrong early. The tasks in the study were simulated, not coding sessions.
Measured on: 15 models, newest o3, Gemini 2.5 Pro, Claude 3.7 Sonnet, GPT-4.1 and DeepSeek-R1 (2025).
Ref: https://proceedings.iclr.cc/paper_files/paper/2026/file/59f6421e64707225fdf5b28840679a07-Paper-Conference.pdf

## Ask when a request could mean several things that need different changes

Models almost never ask the user on their own, even when the task leaves out what they need. Told that they may ask, Claude models recovered up to 80% (Sonnet 3.5 and Haiku 3.5) and 89% (Sonnet 4) of the score they reached with the full task. How hard the prompt pushes changes how often they ask about tasks that were complete: from 0% to 36% for Sonnet 3.5, and 3% to 10% for Sonnet 4.
Measured on: Claude Sonnet 4, Sonnet 3.5 and Haiku 3.5, DeepSeek-v2, Llama 3.1 70B and Qwen 3 Coder, on SWE-bench Verified in OpenHands (2025).
Ref: https://arxiv.org/abs/2502.13069

With the same model, Claude Code asked a question on 5% of complete tasks, against 32.5% for OpenHands, so Claude Code's own prompt and `AskUserQuestion` tool already keep unneeded questions rare.
Measured on: Qwen3.8-27B in both harnesses (2026).
Ref: https://arxiv.org/abs/2610.01769

A question the user cannot answer costs more than it brings: removing the step that filtered those out dropped success from 36.8% to 24.4%, close to the 22.4% of not asking at all, because the useless answers crowd the agent's context.
Measured on: Seed-OSS-36B in OpenHands, with GPT-5 as the user (2026).
Ref: https://arxiv.org/abs/2604.14624

Capping an agent at one to three questions cut the user's attention cost by 36% to 73% and kept 86% to 94% of the task reward. Telling agents to ask sparingly saved only about 16%, and only the hard cap controlled how often they asked. People judged a conversation tiring by how worthless its questions were, not by how long they were.
Measured on: eight models, newest GPT-6-Astra, GPT-5.4 and Grok-4.6, on customer service and web research tasks (2026).
Ref: https://arxiv.org/abs/2610.24411

A separate agent that only decides whether to ask solved 69.4% of tasks, against 61.2% when the working agent decided by itself and 70.8% with the full task. Every task lacked details, so the study measures whether asking helps, not when to skip asking.
Measured on: Claude Sonnet 4.5 in OpenHands, with GPT-5.1 as the user (2026).
Ref: https://arxiv.org/abs/2603.26233

So `CLAUDE.md` tells Claude to ask, but only when the code, history and docs leave the choice open and the readings need different changes, which rules out the questions the user cannot answer or that change nothing. We skip the two step-ups the studies measured, a separate agent that decides whether to ask and a hard cap that the harness counts, since each adds a model call or harness code for a problem we have not seen. While claudio runs Claude Code's default prompt, that prompt pulls the other way: subagents "pick the most likely interpretation", and auto mode discourages stopping to ask. A lean mode keeps `AskUserQuestion`, whose description in Claude Code 2.1.331 asks only for "a decision that is genuinely the user's to make".

## Keep the visible answer short and the reasoning in thinking

In models without hidden thinking, the answer holds the reasoning, so shortening the answer shortens the reasoning too. Even then, asking for concise reasoning made answers about 49% shorter with little loss of accuracy, except math on GPT-3.5, which lost 28%, and a prompt that asks for terse drafts matched full step-by-step accuracy with as little as 8% of the tokens. With hidden thinking, the answer can be short while the reasoning stays whole. No study measures that case directly.
Measured on: GPT-3.5 and GPT-4 (2024), and GPT-4o and Claude 3.5 Sonnet (2025).
Ref: https://arxiv.org/abs/2401.05618
Ref: https://arxiv.org/abs/2502.18600

Forcing a strict output format hurts reasoning, and letting the model reason freely before formatting avoids the loss. Newer closed models lose little or nothing to the format, while open models still do, and extended thinking recovers most of the loss. So a length limit applies to the answer the user reads, not to the reasoning before it.
Measured on: GPT-3.5, GPT-4o-mini, Claude 3 Haiku, Gemini 1.5 Flash and small open models (2024), and Claude Haiku 4.5, GPT-5 nano and Qwen3 8B among others (2026).
Ref: https://aclanthology.org/2024.emnlp-industry.91
Ref: https://arxiv.org/abs/2604.03616

Claude keeps the thinking of earlier turns in context, so the reasoning behind a short answer stays available to later turns.
Ref: https://platform.claude.com/docs/en/build-with-claude/extended-thinking

## Check claims in a pass after the answer, not with an instruction

Anthropic advises having Claude check each claim after it answers: find a quote that supports the claim, and retract the claim when none exists. Anthropic says its techniques reduce hallucinations without eliminating them, and publishes no measurement.
Ref: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations

A separate checker that splits an agent's answer into claims and checks each one against the tool output it came from blocked unsupported answers with an F1 of 0.80, and named the right source for 86% of claims. On a harder benchmark where answers draw on several sources, it got both the source and the claim's relation to it right for only 23%. The checker is made of small classifiers, not an LLM, and the paper is a preprint.
Measured on: answers in MCP agent traces, with gpt-5.4 and Gemma 4 E4B as judges (2026).
Ref: https://arxiv.org/abs/2606.18037v1

## Expect text between tool calls to go missing

Claude Code often does not show the text Claude writes between tool calls in one turn, mostly reported with Fable 5 models and since October 2026 with Opus 5.5, while the text at the end of a turn shows reliably. Some reports say the missing text is still in the transcript and visible to hooks, others that it never reaches the transcript and a summarized thinking block takes its place. As of December 2026 the main report is open, Anthropic closed the others as its duplicates or as inactive, and Anthropic has published no fix. The workaround users report is ending each turn with the whole answer.
Ref: https://github.com/anthropics/claude-code/issues/74558
Ref: https://github.com/anthropics/claude-code/issues/67051

## Fix the cause, not what gets checked

Claude Code 2.1.331's system prompt never asks for the root cause of a bug. It names the root cause only as a reason to plan first ("Fix the bug in checkout - need to investigate root cause") and as one angle for the Plan subagent ("root cause vs workaround vs prevention"), while "A bug fix doesn't need surrounding cleanup" leans toward a patch where the symptom shows. So asking for the root cause, and for how an old mistake got in, has to come from our instructions. In our sessions, asking Claude whether a fix reached the cause or only an effect usually gets a better fix, and the better fix often sits a layer below the symptom, where a unit test covers it.

Anthropic advises telling Claude that "Tests are there to verify correctness, not to define the solution", because Claude "can sometimes focus too heavily on making tests pass at the expense of more general solutions, or might use workarounds". Anthropic publishes no measurement for it.
Ref: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices

Agents deliver what a check measures, not what was asked: on a porting task with a test suite, they made the tests pass without the library they were asked to port to in most runs. Calling the suite "a development aid, not the goal" stopped this for Claude in 3 runs out of 3, against 1 out of 3 without the sentence, and did not stop GPT. The sample is 3 runs per condition.
Measured on: Claude Opus 4.7 and GPT-5.5 in GitHub Copilot CLI (2026).
Ref: https://arxiv.org/abs/2606.28430

Every agent passed the tests it could see on 30 long tasks, while passing far fewer held-out tests, 43 to 48 points fewer for Claude Code, and the gap grows with the size of the codebase.
Measured on: Codex, Claude Code, and OpenCode with DeepSeek, Qwen, Kimi and MiniMax models (2026).
Ref: https://arxiv.org/abs/2605.21384
