# Svelte Express

Express and Svelte starter. The TypeScript server serves the Vite build from `dist/vite` and mounts an API router under `/api`.

## Run locally

Copy `.env.example` to `.env`. Use `PORT=3000` for the demo, which calls `http://localhost:3000/api/test`. Set `CORS=true` while developing so the Vite dev server can call the API.

```bash
cp .env.example .env
npm install
npm run watch
```

`npm run watch` compiles the server with `tsc`, restarts it with nodemon, and rebuilds the frontend with Vite. For production, run `npm run build` and then `npm start`. The build and watch commands require `.env`.

## Docker

Build first, since the image copies `dist/` rather than compiling it:

```bash
npm run build
docker compose up --build
```

The image includes `.env` from build time, so use a demo file without secrets. Compose also reads `.env` at startup and publishes `127.0.0.1:${PORT}`.
