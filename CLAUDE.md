# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm start        # start the server (port 3000 by default)
npm run dev      # start with file-watch auto-restart (Node.js 18+)
PORT=4000 npm start  # run on a custom port
```

## Architecture

The entry point is `src/server.js`, which binds the port and starts listening. All Express app logic (routes, middleware) lives in `src/app.js`, which exports the `app` instance — keeping it separate makes it easy to import in tests without starting the server.

The API is a simple in-memory CRUD resource (`/items`):

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Health check |
| GET | `/items` | List all items |
| GET | `/items/:id` | Get one item |
| POST | `/items` | Create item (`{ name }`) |
| PUT | `/items/:id` | Replace item name |
| DELETE | `/items/:id` | Remove item |

State is stored in a module-level array in `app.js` — it resets on every server restart.
