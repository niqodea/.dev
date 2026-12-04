# Research

Findings about language models that decide how we set up Claude Code: each section states a design rule, then the studies behind it.

## Enforce a behavior with a hook, not one more instruction

Every instruction slightly lowers how well a model follows all the others. In IFScale, the best models followed about 68% of 500 instructions given at once, and every model got worse as instructions were added, some abruptly past a threshold. Instructions placed early fare better at moderate counts, but not at high ones.
Ref: https://arxiv.org/abs/2507.11538

Across ten models, accuracy falls as the number of instructions rises, steadily enough that the instruction count alone predicts accuracy on unseen combinations to within about 10%.
Ref: https://arxiv.org/abs/2509.21051

## Enforce a tool call in the harness

Models are weak at deciding when to call a tool: they call tools they do not need, and skip tools they need. When2Call finds much room for improvement in current models, and another study describes a model that states it needs a tool and still does not call it.
Ref: https://arxiv.org/abs/2504.18851
Ref: https://arxiv.org/html/2605.14038

Claude Code cannot force a tool call: the API's `tool_choice` is not exposed, so a Stop hook that sends Claude back is the way to require one, for example a web search.
Ref: https://code.claude.com/docs/en/hooks

## Review against named criteria, not "make it better"

Without outside feedback, a model asked to review and correct its own answer rarely improves it, and sometimes makes it worse.
Ref: https://arxiv.org/pdf/2310.01798

For code, gains from self-repair are modest and sometimes absent, and the quality of the feedback limits them. Refinement aimed at a specific target, like flagged insecure patterns, does improve the result. So a review pass checks the diff against tests, a linter or named rules like ours.
Ref: https://arxiv.org/pdf/2610.38977

## Keep sessions short and answers lean

Across 15 models, accuracy fell by about 39% on average when the same task was spread over several turns instead of given in one. Most of the loss is unreliability, not lost ability: a model that commits to an assumption early does not recover from it, and long answers that carry extra assumptions make it worse. So start a new session for an unrelated task, and rewind or restart when one goes wrong early. The tasks in the study were simulated, not coding sessions.
Ref: https://proceedings.iclr.cc/paper_files/paper/2026/file/59f6421e64707225fdf5b28840679a07-Paper-Conference.pdf

## Keep the visible answer short and the reasoning in thinking

Asking for concise reasoning made answers about 49% shorter with little loss of accuracy, except on math for the weakest model tested.
Ref: https://arxiv.org/abs/2401.05618

Forcing a strict output format hurts reasoning, and letting the model reason freely before formatting avoids the loss. So a length limit applies to the answer the user reads, not to the reasoning before it.
Ref: https://aclanthology.org/2024.emnlp-industry.91

Claude keeps the thinking of earlier turns in context, so the reasoning behind a short answer stays available to later turns.
Ref: https://platform.claude.com/docs/en/build-with-claude/extended-thinking
