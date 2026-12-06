# Svelte Express

Template for an Express server in TypeScript with a Svelte frontend built by Vite. The server serves the built app from `dist/vite` and mounts JSON routes under `/api`.

## Run locally

Copy `.env.example` to `.env` and set `PORT`. Set `CORS=true` while developing, because the Vite dev server runs on its own port and calls the API across origins.

```bash
cp .env.example .env
npm install
npm run watch
```

`npm run watch` compiles the server with `tsc`, restarts it with nodemon, and rebuilds the frontend with Vite. For a production build, run `npm run build` and then `npm start`, which runs `dist/node/index.js`. Both stop with a message if `.env` is missing.

## Docker

Build first, since the image copies `dist/` rather than compiling it:

```bash
npm run build
docker compose up --build
```

The container reads `.env` from the project root and publishes `127.0.0.1:${PORT}`.
