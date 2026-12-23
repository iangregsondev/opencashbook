# Architecture

How opencashbook is put together, where new code goes, and how it is run, tested and packaged. Terms are defined in the [glossary](../GLOSSARY.md), and the reasons behind the main decisions are in [docs/adr](./adr/).

> **This is the plan. Only the scripts are built so far.** Update this page when the code turns out differently.

## Overview

```mermaid
flowchart LR
  browser["React app in the browser"] -->|"requests"| go["Go program"]
  go -.->|"what changed"| browser
  go --> db[("PostgreSQL")]
  go --> files["Receipt files"]
```

| Part | Built with | Why |
| --- | --- | --- |
| Backend | Go | It builds into one program that is simple to host. See [ADR 0004](./adr/0004-go-and-react-in-one-program.md) |
| Database | PostgreSQL | See [ADR 0005](./adr/0005-postgresql.md) |
| Database code | `sqlc` and `goose` | Queries stay plain SQL that anyone can read, and `sqlc` generates typed Go from them. `goose` can run migrations from inside the app, so owners have no extra step |
| API | Connect RPC, with the contract in `.proto` files managed by Buf | See [ADR 0006](./adr/0006-connect-rpc.md) |
| Frontend | React, TypeScript, Vite, TanStack Query and Effect | See [ADR 0004](./adr/0004-go-and-react-in-one-program.md) and [ADR 0007](./adr/0007-effect-with-tanstack-query.md) |
| Pages and links | TanStack Router | A link to a page that doesn't exist fails to compile |
| Running tasks | Nx | It skips work that a change doesn't affect, such as the frontend checks after a change to Go only |
| Monitoring | OpenTelemetry, off by default, with metrics that Prometheus can collect | See [ADR 0011](./adr/0011-monitoring-with-opentelemetry.md) |

## Layout

```text
opencashbook/
├── proto/              # the API contract
├── cmd/opencashbook/   # the program: server, backup, restore, reset password
├── internal/           # Go code, one package per subject
│   ├── expense/        # for example: its rules, tests and SQL queries
│   └── gen/            # generated from proto/ and the SQL queries
├── migrations/         # database changes
│   └── embed.go        # puts them inside the Go program
├── web/                # the React app
│   ├── embed.go        # puts the built app inside the Go program
│   ├── e2e/            # Playwright tests
│   └── src/
│       ├── routes/     # pages
│       ├── features/   # one folder per subject
│       ├── components/ # shared UI
│       ├── lib/        # shared code that isn't UI
│       └── gen/        # generated from proto/
├── Dockerfile          # builds the app image
├── compose.yaml        # the example for owners: the app and PostgreSQL
├── buf.yaml, buf.gen.yaml, sqlc.yaml   # settings for generating code
├── go.mod
├── package.json
└── nx.json
```

Create a folder when there is a file to put in it, not before.

### Where new code goes

| Adding | Put it in |
| --- | --- |
| A call to the API, or an error it can return | `proto/`, then generate the code for both sides |
| Business rules, such as how an expense becomes entries in the books | `internal/<subject>/`, such as `internal/expense/` |
| A database query | `internal/<subject>/<subject>.sql`, such as `internal/expense/expense.sql`, then generate the Go code |
| A change to the database | A new file in `migrations/`. Never edit one that has been released |
| A command run on the server | `cmd/opencashbook/`, kept thin, with the work in `internal/` |
| A page | `web/src/routes/`, kept thin, with its content in a feature |
| Anything about one subject in the frontend | `web/src/features/<subject>/`, such as `features/expenses/` |
| A button or dialog that knows nothing about accounting | `web/src/components/` |
| The Effect runtime, or the adapter that runs Effect inside Query | `web/src/lib/` |
| A Go or Vitest test | Beside the code it tests |
| A Playwright test | `web/e2e/` |

- **Use the same subjects on both sides**, so expenses are easy to find in either. Go packages are singular (`expense`) and frontend folders plural (`expenses`), as is usual for each.
- **Features don't import each other.** If a page needs two, the page combines them.
- **Keep business rules out of the API code**, so another API can be added later.
- **Never edit generated code.** Commit it, and CI fails if it is out of date.

Nx has no official Go plugin, so the Go files each task depends on are listed by hand.

## Scripts

Scripts are small programs that help run the project and aren't part of the app.

- **Language:** plain JavaScript in `.mjs` files, which Node runs without a build step.
- **Place:** `.github/scripts/`, if a workflow runs them.
- **Tests:** beside the script, as `<script>.test.mjs`, using `node:test` and `node:assert/strict`.
- **Packages:** no npm packages, unless agreed in the issue.
- **Shell:** fine in a workflow for a few commands. Logic worth testing moves to a script.

Anything owners run on their server is written in Go, in `cmd/opencashbook/`.

## How it behaves

### Signing in

Users sign in with an email address and password.

On a new installation, the first visit shows a setup page. It asks for a code printed in the server's log, so a stranger who finds the server can't claim it. The first user becomes an administrator, and then creates the first company.

A forgotten password is reset with a command on the server, so email isn't needed.

### Access

Administrators add users and companies, and decide who can access which company. Whoever creates a company gets access to it. Administrators don't see other companies' books unless they give themselves access.

In the first version, anyone with access to a company can do everything in it.

Every request is checked in Go, and PostgreSQL also refuses rows from other companies. See [ADR 0005](./adr/0005-postgresql.md).

### Several people at once

When something in a company changes, the server tells the open pages of users with access to that company, and they load it again. If someone loses access, their updates stop. A page also reloads its data after losing its connection, so a missed message does no harm. Nothing replaces what someone is typing. See [ADR 0006](./adr/0006-connect-rpc.md).

If two people edit the same thing, the first save wins. Each record has a version number, and the server refuses a save based on an old one and says why. Nothing is locked, so nobody is blocked by a page left open.

### Files

Receipt files are kept in a folder on the server, outside the app's container, so that upgrading the app doesn't delete them. The database records which company and expense each one belongs to.

Uploads go through Connect RPC, with a size limit. Downloads, such as a receipt or a sales invoice's PDF, use an ordinary web address.

Row-level security doesn't protect files in a folder. Before saving or sending one, Go must check that the user has access to its company.

### Monitoring

Owners can turn on metrics and traces. The app must work fully without them, and carry on if traces can't be delivered. A wrong setting stops the app at startup.

Never put company, user or record IDs in metrics. Traces may contain IDs, but never financial or personal data. Always use placeholders such as `$1` in database queries, because the query text appears in traces. See [ADR 0011](./adr/0011-monitoring-with-opentelemetry.md).

### Money

See [ADR 0008](./adr/0008-money.md). For IVA, add up the lines for each IVA type, then calculate the IVA and round it once. This still has to be checked with a gestor.

## Development

PostgreSQL runs in Docker. Go and Vite run directly on your machine, and one command starts everything. Vite passes API requests on to Go, so the browser sees a single address.

## Testing

| What | How |
| --- | --- |
| Backend | Go tests, using a real PostgreSQL for anything that touches the database |
| Frontend | Vitest |
| Whole journeys, such as signing in | A few Playwright tests |
| Scripts | `node:test`, beside the script |

Tests must prove that one company's data can't be reached from another, and that each expected error reaches the frontend as the right one.

### Tests come first

List the behaviours to test, starting from the issue's acceptance criteria. Then take them one at a time, using red, green, refactor:

1. **Red:** write one test, run it, and check that it fails for the reason you expect. A test that passes straight away, or fails because of a typo, proves nothing.
2. **Green:** write just enough code to make it pass.
3. **Refactor:** tidy up, with all the tests still passing.

Then start again with the next behaviour. Don't write all the tests first: each one teaches you something about the design that can change the next.

For a bug, start with a test that reproduces it.

Generated code, settings and purely visual changes don't need a test first. If anything else isn't worth testing, say why in the PR.

A PR doesn't show which came first, but every change in behaviour needs a test that fails without it.

## Running it on a server

**Packaging:** one app image for Intel/AMD and ARM servers, with an example Docker Compose file that adds PostgreSQL. Owners put their own HTTPS proxy in front. We document one, and test that live updates get through it.

**Backup:** one command saves the whole installation, both the database and the receipt files, into one file. Another restores it onto a new server. Restoring takes every company back to that moment.

**Upgrades:** back up, download the new version and restart. The app updates its own database, and won't start if the database is newer than the app. Going back a version means restoring the backup.

**Settings:** whoever runs the app can change its link to the source code, so the link is a setting on the server, not something fixed when the app is built.

## Not decided yet

- How a user stays signed in: decide with sign-in.
- Which HTTPS proxy to document: decide with live updates, which need testing through it.
- How app text and account names are translated: decide with sign-in, before there are many pages.
- How PDFs are made: decide with sales invoices. Running a whole browser on the server would make the app image much bigger.
- How to move a single company between installations: not planned for the first version.
