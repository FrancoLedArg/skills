# Notes from our sessions about how we write code in the booking app

In the order they came up. When two notes disagree, the later one wins.

- Write clean and readable code.
- Tests use Jest.
- Nobody should import `moment` any more. We use `date-fns`.
- The server runs in UTC and the hotels are in Chile. "Today" always means the day in `America/Santiago`. At night the server is already on the next day, and we once charged guests for a day too many.
- When an action gets a booking ID, the booking may have been deleted by somebody else. Look for it first and return `notFound()`.
- Uploaded photos need a maximum size. Marta and I are still discussing the number.
- We moved from Jest to Vitest. Tests sit next to the file they test.
- I keep finding functions of ours with one caller. Only make a function when a second place needs it.
- Keep components reasonable.
