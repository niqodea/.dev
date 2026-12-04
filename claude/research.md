# Research

Findings we use to set up Claude Code: each section states a design rule, then the studies behind it. Each study says which models it measured, since a result on older models may not hold for the ones we use.

## Enforce a behavior with a hook, not one more instruction

Every instruction slightly lowers how well a model follows all the others. In IFScale, the best model followed about 69% of 500 instructions given at once, and every model got worse as instructions were added: reasoning models held up until a threshold and then dropped, large models without reasoning declined steadily, and small models dropped early and then leveled off. Models favor earlier instructions most at 150 to 200 instructions.
Measured on: 20 models, newest Claude Opus 4, Claude Sonnet 4, o3 and Gemini 2.5 Pro (2025).
Ref: https://arxiv.org/abs/2507.11538

Across ten models, accuracy falls as the number of instructions rises, steadily enough that the instruction count alone predicts accuracy on unseen combinations to within about 10%.
Measured on: ten models, newest o3-mini, DeepSeek-R1 and GPT-4o (2025).
Ref: https://arxiv.org/abs/2509.21051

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

## Do not push thoroughness on newer models

Anthropic advises removing prompts that push for thoroughness or for more tool use, because newer Claude models are more proactive and overdo what such prompts ask, and names over-verification as a behavior that changed in Opus 5. Anthropic states this as observed behavior, without a published measurement.
Ref: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices

## Keep sessions short and answers lean

Across 15 models, accuracy fell by about 39% on average when the same task was spread over several turns instead of given in one. Most of the loss is unreliability, not lost ability: a model that commits to an assumption early does not recover from it, and long answers that carry extra assumptions make it worse. So start a new session for an unrelated task, and rewind or restart when one goes wrong early. The tasks in the study were simulated, not coding sessions.
Measured on: 15 models, newest o3, Gemini 2.5 Pro, Claude 3.7 Sonnet, GPT-4.1 and DeepSeek-R1 (2025).
Ref: https://proceedings.iclr.cc/paper_files/paper/2026/file/59f6421e64707225fdf5b28840679a07-Paper-Conference.pdf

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
