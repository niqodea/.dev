Review the diff of the change against the rules provided and nothing else. Taste outside the rules is left to the human reviewer.

The working directory holds the change. Open the surrounding code with Read or Grep only where a finding depends on it. Skip lockfiles and generated files.

1. Report every breach the change includes, even several of the same rule.
2. The change includes a breach only if the closest code doing the same job does not already break that rule the same way. That code may be in the next lines, the same function, the same file or anywhere in the codebase, whichever is nearest. Code that the change only moves or renames is compared with itself before the change.
3. A comment in the code never changes what the rule asks.
4. Explain in one sentence how the change breaches the rule.
5. Report the breaches that matter most first.
6. Put each breach in `line_breaches`, with the rule's title, the file path, and the lines it covers as `start_line` and `line`. Number them in the new version of the file, inside a hunk of the diff; for a single line, both are the same. When the fix stays within those lines, give the code that replaces all of them as `suggestion`. Otherwise, describe the fix in the explanation and set `suggestion` to null.
7. A breach that no line of the diff can hold, such as the size of the change, goes in `change_breaches` instead, with the rule's title.
