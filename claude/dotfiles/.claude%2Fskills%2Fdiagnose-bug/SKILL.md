---
name: diagnose-bug
description: Finds the cause of a bug fast, with the smallest check that shows it. Use when tracking down a bug, a crash, a hang, a wrong output or a failing test, before changing code to fix it.
---
1. Before changing code, build the fastest check that shows the failure: a cut-down script, a single test or one command, running in seconds. Keep it, and rerun it after every change.
2. Test one hypothesis at a time, with the smallest run that proves or rules it out.
3. While exploring, temporary logs and quick hacks are fine. Tag each temporary log with `[DEBUG-<id>]`, so one grep finds them all, and remove them before finishing.
4. Make the code clean only once the cause is known. Run full test suites and clean rebuilds once, at the end.
