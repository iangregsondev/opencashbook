# Store final amounts in whole cents, and prices as exact decimals

A final amount, such as a sales invoice's total or a line in the books, is a whole number of the currency's smallest unit, stored with its currency: €10.50 is `1050 EUR`. Whole numbers make it easy to check that entries balance exactly. Unit prices, quantities and rates are exact decimals, because rounding them too early gives wrong totals: 1,000 units at €0.0125 cost €12.50, not €10.00.

## Considered Options

- **Floating-point numbers**: the default in JavaScript, but they can't hold most decimal amounts exactly, so totals drift.
- **Whole cents for everything**: simpler, but can't hold a price such as €0.0125.
- **Exact decimals for everything**: also correct, but nothing would stop an amount in the books from having a fraction of a cent.

## Consequences

Not every currency has cents: the yen has no decimals and the Kuwaiti dinar has three. An amount can't be read without its currency.

Go does all the calculations that count. The browser only displays amounts, or shows a preview.

A foreign currency expense stores two amounts: the original, and the euros the bank charged.
