# Svelte Express

Express and Svelte starter. The TypeScript server serves the Vite build from `dist/vite` and mounts an API router under `/api`.

## Run locally

Copy `.env.example` to `.env`. Use `PORT=3000` for the demo, which calls `http://localhost:3000/api/test`. Set `CORS=true` while developing so the Vite dev server can call the API.

```bash
cp .env.example .env
npm install
npm run watch
```

`npm run watch` restarts Express when the server code changes and runs the frontend at <http://localhost:5173>. To build `dist/vite` and serve it from Express, run `npm run build` and then `npm start`.

## Docker

Build first, since the image copies `dist/` rather than compiling it:

```bash
npm run build
docker compose up --build
```

The image includes `.env` from build time, so use a demo file without secrets. Compose also reads `.env` at startup and publishes `127.0.0.1:${PORT}`.

## License

Public domain under the [Unlicense](LICENSE).
