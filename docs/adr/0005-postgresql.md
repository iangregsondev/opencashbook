# Use PostgreSQL, and let it help keep companies apart

All data except receipt files is stored in PostgreSQL. It handles many people writing at once and suits the hosted service we may offer later. It also gives us a second barrier between companies: Go checks access on every request, and PostgreSQL's row-level security refuses rows from any other company, even if a query forgets to filter by company.

## Considered Options

- **SQLite**: large enough for this app, and simpler to run and back up because it is a single file. But it allows only one writer at a time and has no row-level security.
- **Access checks in Go alone**: less to set up, but a single forgotten filter could show one company's books to another.
- **Receipt files in the database as well**: row-level security would protect them, and there would be only one thing to back up. But scans would soon take up most of the database, so they go in a folder, and the database keeps their details.

## Consequences

Owners run a second container. Every database transaction that touches a company's data must first say which company it is for.

The app needs two database users. Requests use a restricted one, which row-level security applies to. Upgrades and backups use a more powerful one, because they change tables and read every company's data. PostgreSQL skips row-level security for powerful users, so requests must never use that one.

Tests run against a real PostgreSQL, because a fake one can't prove that companies are kept apart. They must also prove that requests use the restricted user.
