# Review

`/rules-review [base]` reviews a change in the current git repository against the rules in `rules/`, and prints the breaches it finds. The change is what the working tree holds on top of `base`, `HEAD` by default, untracked files included, so it covers work not yet committed.

It reviews in stages, as [uReview](https://www.uber.com/blog/ureview/) at Uber and [BitsAI-CR](https://arxiv.org/abs/2501.15134) at ByteDance do:

1. Three passes find candidate breaches, following `find.md`. Each reads the diff in another order and the rules in another order, since one pass pays most attention to what it reads first and finds different breaches on each run.
2. One pass checks every candidate, following `check.md`. It drops the wrong ones, merges duplicates, and puts the most important first.

Each pass is a `claude --print` call that can only read the repository, and never saw the session that made the change.

Only we start it, by typing `/rules-review`: the skill sets `disable-model-invocation`, so Claude never sees it and costs no context for it. The session then shows the breaches, and changes only the ones we pick.
Ref: https://code.claude.com/docs/en/skills#control-who-invokes-a-skill

## Rules

The rules are checked after Claude writes, instead of loaded while it works, since every loaded instruction makes Claude follow the others a little less, as the studies under "Enforce a behavior with a hook, not one more instruction" in [`../research.md`](../research.md) show. Reviewing against named rules is our extension of "Review against named criteria, not 'make it better'" there.

A rule with a `paths:` list in its front matter, as Claude Code reads it, applies only to a change that touches a matching file.

Each rule enters as `../research.md` describes, once a test shows it helps, and is listed here with the failure it catches. None has entered yet: the first candidate, on writing plainly, waits for its test in [`../../TODO.md`](../../TODO.md).
