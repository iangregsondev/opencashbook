# Use Connect RPC, with expected errors in the contract

The frontend and backend share one contract, written in `.proto` files, and the types for both sides are generated from it. Each call's response is a `oneof`: exactly one of the result or the errors that call is expected to return, such as a sales invoice that was already issued. The frontend code must check that it handles every case, so if we add an error and forget to handle it, the frontend doesn't compile.

Live updates use a Connect stream. The server only says what changed, and only to users with access to that company. The page then loads the data again through a normal call.

## Considered Options

- **OpenAPI**: also generates types for both sides, can list errors for each endpoint, and is easier for outsiders to use. But describing live updates is new in version 3.2, and we haven't checked how well tools support it. Effect's generated client also relies on modules that Effect marked as unstable when we chose (version 4.2).
- **Connect's own error details**: the usual way to send typed errors, but the contract can't say which errors a call may return, so a forgotten one would go unnoticed.
- **Server-sent events (SSE)** for live updates: works well, but would be a second way of talking to the server, outside the contract.
- **Sending the changed data itself**: saves a request, but the same data would reach the page in two ways, and a missed update would leave it wrong.

## Consequences

Problems that any call can have, such as not being signed in or the database being unavailable, stay ordinary Connect errors. So does anything unexpected. The status page's call is an exception: its job is to report on the database, so there `DatabaseUnavailable` is an expected error.

Expected errors count as successful requests, so the server must log them itself. Go doesn't check that every internal error is turned into one from the contract, so tests must.

The contract is for our own frontend only. An API for outsiders would be a separate decision.

Uploads go through Connect too, so that problems such as an unsupported file type are expected errors. Each call holds the whole file, so uploads need a size limit. Downloads use ordinary web addresses instead, because that is how browsers open and save files.
