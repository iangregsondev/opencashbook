# Use Effect in the frontend, with TanStack Query for server data

The frontend uses Effect so that errors are part of each function's type and can't be silently ignored. TanStack Query loads and caches data from the server. One small adapter of our own runs Effect code inside Query and keeps the error types, which are otherwise lost when an Effect becomes a Promise.

## Considered Options

- **TanStack Query without Effect**: less to learn, but errors would have no reliable type.
- **Effect Atom instead of TanStack Query**: made for Effect, so it needs no adapter, but Effect marked it as unstable when we chose (version 4.2).
- **Zod for checking data**: widely known, but Effect Schema does the same job and is already part of Effect.

## Consequences

The whole app shares one Effect runtime. Many separate runs on it are normal in React. Components use Query as usual and never run Effect code themselves.

Contributors need to know some Effect to work on the frontend.
