# RTK Query CRUD

A small task list built to work through Redux Toolkit Query: one API slice, generated hooks, cache tags and an optimistic update.

## What it does

- `src/apiSlice.js` defines the API with `createApi` and `fetchBaseQuery`, pointed at `http://localhost:3000`.
- `getTasks` reads `/tasks` and reverses the list so the newest task comes first.
- `addTask` posts a task and updates the cache optimistically in `onQueryStarted`, rolling the change back if the request fails.
- The `Tasks` tag invalidates the list after a mutation, so the UI refetches without hand-written state.
- `Home.jsx` renders the list and `TaskItem.jsx` handles a single task.

## Running it

Two processes: the JSON server and the app.

```bash
npm install
npm run json-server
```

In a second terminal:

```bash
npm run dev
```

The JSON server serves `db.json` on port 3000, which is the base URL in the API slice. Vite serves the app on 5173.
