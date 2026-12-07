# Write Plainly

Write what happens, and to what, in the plainest words that say it.
A phrase the reader has to translate or guess at costs them time, and they can guess wrong.

## Why

- **Fast**: The reader understands each comment on the first read.
- **Unambiguous**: Two readers take the same meaning from the same words.
- **Checkable**: The reader can compare a comment with the code and see whether they agree.

## Bad

- `# The payment API doesn't like euros`: code does not like or want anything, so describing it as a person hides what it does.
- `# Stock is the part with no single owner`: a clever name for a fact makes the reader guess the fact.
- `# Stock in an abandoned basket gets back in play`: an idiom has to be translated back into what the code does.
- `# Stock reservation happens on basket creation`: a noun made from a verb drops who does what.
- `# The label covers the barcode, so it must be smaller`: an "it" after two nouns can point at either one.
- `# Resend orders that seem shipped`: "seem" says how a thing looks, not what state it is in.
- `# Validate the postcode at the boundary`: a general word fits many parts of the code, so it points at none.
- `# Send the courier only what it needs`: "what it needs" leaves out the list the reader is looking for.

## Good

- `# The payment API rejects a total with decimals`
- `# The warehouse also changes the stock count`
- `# Items in an unpaid basket go back on sale after 15 minutes`
- `# Hold the stock when the shopper creates a basket`
- `# The label covers the barcode, so print the label smaller`
- `# Resend orders the courier never scanned`
- `# Validate the postcode in the checkout API`
- `# Send the courier only the name and the address`

<!-- Ref: https://google.github.io/eng-practices/review/reviewer/looking-for.html#comments -->
