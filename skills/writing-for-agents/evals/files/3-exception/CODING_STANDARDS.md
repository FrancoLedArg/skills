# Coding standards

## Saving data

- Every write is a server action in `src/actions/`.
- An action checks the session first with `requireUser()`.
- An action parses its input with the zod schema from `src/validation/`.
- Never write to the database from a page.
- After a write, call `refresh()`, so that the list shows the change.
- An action returns errors to the form with `returnError()`. It does not throw.
- When an action receives an ID, it looks for the row first and returns `returnError("Not found")` when there is none.
- Remember that all writes, with no exception, go through server actions.
- Saving a draft does not call `refresh()`: it made typing slow.

## Reading data

- A page reads through a function in `src/data/`, which checks the session with `requireUser()`.
- Reads never go in an action.
- As said above, pages do not write to the database.
