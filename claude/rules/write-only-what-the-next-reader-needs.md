# Write Only What the Next Reader Needs

What you write into the project is the least its next reader needs to know.
Everything past that is noise they have to read through, and it goes out of date.

**Note**:
- Keep the reason for a choice the next reader would otherwise undo: what rules out the obvious alternative, not the story of how you got there.
- The reader was not there when you wrote it. The question somebody asked you, the version you tried first and examples taken from the one case you were working on mean nothing to them.

## Why

- **Short**: A reader gets the fact without following an argument to it.
- **Findable**: The one reason that matters is not buried among the ones that do not.
- **Trusted**: A reader who only ever finds what matters keeps reading what you write.

## Bad

```py
def sync_stock(warehouse: Warehouse, shop: Shop) -> None:
    # We first sent these in parallel, as the review asked, but the SKU-42
    # update kept failing with a 429 during the Black Friday load test, so we
    # went back to one at a time
    for item in warehouse.list_items():
        shop.set_stock(item.id, item.count)

# The reader learns how the loop came about, and still cannot tell whether
# making it parallel again is safe
```

## Good

```py
def sync_stock(warehouse: Warehouse, shop: Shop) -> None:
    # The shop API accepts one request at a time per account
    # Ref: https://docs.shop.acme.com/rate-limits
    for item in warehouse.list_items():
        shop.set_stock(item.id, item.count)
```

<!-- Ref: https://google.github.io/eng-practices/review/reviewer/looking-for.html#comments -->
