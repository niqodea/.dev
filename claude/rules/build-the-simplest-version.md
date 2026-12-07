# Build the Simplest Version That Meets the Requirement

Build the simplest thing that satisfies the requirements you were actually given.
The elaborate version costs review, tests and maintenance from the day you write it, and nobody may ever ask for the thing it was built for.

**Note**:
- Going past the simplest version is right when you can name what makes it worth it: a measurement showing the simple one is too slow, or a change somebody has already scheduled. If you cannot name it, you are guessing.
- Simplest means fewest moving parts, not lowest quality. The simple version gets the same types, tests and error handling as anything else.

## Why

- **Cheap**: You maintain only what somebody asked for.
- **Informed**: You build against the requirement you have, not the one you imagined.
- **Reversible**: Extending the simple version later is easier than undoing the wrong guess.

## Bad

```py
class ShippingPricer:
    def __init__(
        self,
        rates: dict[Region, Rate],
        strategy: PricingStrategy,
        currency: Currency,
    ) -> None:
        ...

    def get_price_cents(self, region: Region, grams: int, at: datetime) -> int:
        ...

# We ship one country at a flat rate per region. Nobody asked for weight
# bands, for a second currency, or for the price to depend on the date
```

## Good

```py
SHIPPING_PRICES = {Region.NORTH: 450, Region.SOUTH: 350}

def get_shipping_cents(region: Region) -> int:
    return SHIPPING_PRICES[region]
```

<!-- Ref: https://google.github.io/eng-practices/review/reviewer/looking-for.html#complexity -->
