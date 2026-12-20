# Self-hosted first, with many companies in one installation

opencashbook is a web app that people run on their own server, and one installation can hold the books of many companies. We chose this so owners control their own data, a gestor can be given access to several companies, and we can add a hosted service later without rebuilding the core. We plan to offer one once the product is proven.

## Considered Options

- **Desktop app**: simpler to run and back up, but hard to share with a gestor or use from a phone.
- **Hosted service first**: easier for users, but makes us responsible for other people's financial data before the product is proven.
- **One company per installation**: keeps each company's data apart by design, but a gestor would need a separate login for every client.

## Consequences

All of a company's data must be kept separate from every other company's, and one company's books must never be visible to users without access to it. Owners are responsible for their own backups, so backup and restore is part of the first version.
