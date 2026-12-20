# Use double-entry accounting

Despite its name, opencashbook keeps double-entry books: every event is recorded as balanced entries, not as a single line of money in or out. The first users are Spanish limited companies (SLs), which need formal accounts. The books must support financial reports and tax returns, and be familiar to the accountants who work with them.

## Considered Options

- **Simple cashbook**: quicker to build and easier to understand, but it can't produce a balance sheet on its own, and adding double-entry later would mean rebuilding the core.

## Consequences

Most users aren't accountants, so the app creates the entries from everyday actions such as recording an expense. Users shouldn't need to know debits and credits.
