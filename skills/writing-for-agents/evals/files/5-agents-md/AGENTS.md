# AGENTS.md

Invoicing app for small shops.

You are an expert senior engineer. Think carefully and write high quality code.

## Commands

- `npm run dev` starts the app.
- `npm run build` builds the app.
- `npm run lint` runs ESLint.
- `npm run test` runs the tests.

## Rules

- Amounts are stored in cents, as whole numbers. Rounding decimals once sent 212 wrong invoices.
- Follow best practices.
- The app uses Jest for its tests.
- Commit only when the user says so.

## Database migrations

- Write a migration with `npm run db:generate`, never by hand.
- Read the SQL before you commit it: a renamed column is generated as a delete and an add, which loses the data.
- To rename a column, edit the SQL to `ALTER TABLE ... RENAME COLUMN`.
- Put the migration in the same commit as the change to `src/db/schema.ts`.
- A migration that is already on `main` is not edited. Write a new one.
- Run `npm run db:check` after the migration. It must print `0 differences`.

## PDF invoices

- Invoices are drawn with `src/pdf/render.ts`.
- The tax office rejects a PDF without embedded fonts. Load fonts with `embedFont()`.
- Compare the result with `src/pdf/samples/`, which the tax office approved.
