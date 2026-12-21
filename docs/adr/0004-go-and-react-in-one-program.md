# Serve the React app from the Go program

The backend is written in Go and the frontend in React and TypeScript, in one repo. The React app runs entirely in the browser: Vite builds it, and the built files are placed inside the Go program, which serves them along with the API. Owners run one app container plus the database, and never need Node.js in production.

## Considered Options

- **Rendering pages on a server**, such as with TanStack Start: useful for public pages that must load fast or be found by search engines. This app sits behind a sign-in, so it gains little, and owners would have to run Node.js as well.
- **Separate containers for React and Go**: each could be updated alone, but owners would have more to run, and the two could end up on versions that don't match.

## Consequences

The frontend and backend are always released together. A browser tab left open during an upgrade still runs the old frontend, so it must cope with answers it doesn't recognise.
