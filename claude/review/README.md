# Review

`/rules-review [base]` reviews a change in the current git repository against the rules in `rules/`. The change is what the working tree holds on top of `base`, `HEAD` by default, untracked files included, so it covers work not yet committed. Why we review rules instead of loading them, and each choice below, is in "Check our rules in a review, and change them by proposal" in [`../research.md`](../research.md).

1. Three passes find candidate breaches, following `find.md`. Each reads the diff and the rules in another order, since one pass pays most attention to what it reads first.
2. One pass checks every candidate, following `check.md`. It drops the wrong ones, merges duplicates, and puts the most important first.

Each pass is a `claude --print` call that can only read the repository, and never saw the session that made the change.

Only we start it: the skill sets `disable-model-invocation`, so Claude cannot start the review itself. The session's Claude then fixes each breach it agrees with, and skips the others with a one-line reason each, without asking us.

## Rules

- `../rules/`, the pool, holds every rule we have written, one file each: one behavior, why it matters, bad and good examples, and a `<!-- Ref: <link> -->` comment when an outside source backs it. The audit finds a rule's breaches by its title, so a title is unique and never changes.
- `rules/` here holds links to the pool rules the review checks.
- A rule a program can check becomes a lint check instead.
- A rule loaded while Claude works is the exception, for a breach that costs much to undo once the code exists, and it is tested as "Test" in `../research.md` describes.

## How the rules change

We, or a Claude workflow, propose every change, quoting its evidence, and we accept or reject it when we set out to improve the rules, never in the middle of work. A proposal keeps its evidence and our answer outside git, as "Record" in `../research.md` says, and a rejection keeps its reason, so the same proposal does not come back.

- Into the pool: a failure we corrected that no rule covers, or a practice a source names. It must not contradict a rule already there, since every change would then break one of the two.
- From the pool into the review: Claude's work showed the rule's failure in independent sessions, more than once, as "Warrant" in `../research.md` asks. It gets a link in `rules/`.
- From the review back to the pool, at the audit:
  - Noisy: the sessions skipped most of its breaches, and still did after we rewrote its examples once.
  - Silent: it found nothing since the last audit, and a sample of recent changes shows that Claude follows it, not that the review misses its breaches. A rare failure cannot be shown gone this way, as "Removal" in `../research.md` says.
- Out of the pool for good: its practice is outdated, it contradicts a rule we keep, or it stayed noisy after every rewrite. A rule Claude now follows only leaves the review, since a later model may need it again.

## Audit

With each new model, and every few weeks, Claude reads the transcripts of the reviews since the last audit: each rule's breaches, and which the sessions fixed or skipped, with their reasons. It checks a sample by hand against the rule, and proposes the moves above. It also reviews the same changes with Sonnet. If Sonnet finds about the same breaches as Opus, Sonnet replaces Opus, since Sonnet costs less.
