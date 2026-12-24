# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project
ChessIQ: enter a Chess.com username, import games via the public API, analyze every move with Stockfish, and surface patterns (weak openings, recurring mistakes, trends over time). The owner is using it to learn Claude Code, Python APIs, and data analysis. Build milestone by milestone, testing each before moving on. The current plan (v2: a public app at maxwellrobbins.com/chessapp) is in `C:\Users\maxwell.robbins\.claude\plans\steady-wondering-minsky.md`.

Deployment target: the backend runs as a Docker image on Render's free tier (`render.yaml`, `backend/Dockerfile`) with Neon Postgres. The frontend will be a Next.js static export (`basePath: /chessapp`) on GitHub Pages.

## Commands (run from `backend/`)
- Install: `python -m venv .venv` then `.venv/Scripts/python -m pip install -r requirements.txt`
- Dev server: `.venv/Scripts/python -m uvicorn app.main:app --reload` (API docs at http://127.0.0.1:8000/docs)
- Tests: `.venv/Scripts/python -m pytest -q`; one test: `.venv/Scripts/python -m pytest tests/test_jobs.py::test_enqueue_and_queue_position`
- New migration after a model change: `.venv/Scripts/alembic revision --autogenerate -m "describe change"`, then review the file in `migrations/versions/`. Migrations run automatically at app startup (`run_migrations()` in the lifespan).
- Stockfish: set `STOCKFISH_PATH` in `backend/.env` (see `.env.example`) or put `stockfish` on PATH.

## Architecture
- `backend/app/`: FastAPI + SQLModel + python-chess. Modules:
  - `chesscom.py`: API client and opening names.
  - `models.py`
  - `analysis.py`: Stockfish eval and move classification.
  - `jobs.py`: a global queue served by `ANALYSIS_WORKERS` threads, each with its own single-threaded Stockfish process (default: min(4, cores−1); Docker sets 1 for Render's free tier). Workers claim round-robin across users (least recently served user first, newest game first within a user) with a conditional UPDATE to `analyzing`, so no two take the same game. Queued games survive restarts, and `analyzing` ones are re-queued at startup. SQLite runs in WAL mode with a 30 s busy timeout for the concurrent writers.
  - `patterns.py`: tactic tags, from the position plus the opponent's best reply.
  - `stats.py`: pandas aggregation and the study plan. The moves DataFrame is cached per user, keyed by analyzed-game count. Phase and tags are computed at query time, not stored.
- Browser analysis: capable desktop visitors run Stockfish 17.1 (full NNUE, single-threaded WASM, copied into `frontend/public/engine/` by `scripts/copy-engine.mjs` before dev/build, gitignored) in a Web Worker. `useBrowserAnalysis` claims one of the player's games (`POST /players/{u}/client-claim`, which returns a lease token), evaluates each position, and posts the evals (`/games/{id}/client-result`). The server validates them and grades moves with the same `build_rows()`. Leases expire after `CLIENT_LEASE_SECONDS` (120). A hidden or closed tab releases its game. Server and browser both send `ucinewgame` per game with Threads 1 and Hash 64, so their results are identical. **Keep the Dockerfile's `SF_VERSION` and the npm `stockfish` version on the same Stockfish release.**
- Keep-awake: a cron-job.org job (set up outside this repo) sends `GET /health` every 10 min so the free Render instance (and its worker) doesn't sleep after 15 idle minutes. Don't move this back to GitHub Actions: its scheduled runs came hours apart and often got HTTP 429 before reaching the app. Always on uses up to 744 of Render's 750 free hours a month, so keep only one free web service in the workspace. The pings keep an awake server awake but don't reliably wake a sleeping one: if the job's history shows repeated 503s, open `/health` once in a browser.
- `POST /players/{u}/sync` = import + enqueue. Import is capped by `MAX_IMPORT` (default 100). It's rate-limited per IP with `slowapi`, and CORS comes from `ALLOWED_ORIGINS`.
- `backend/app/static/index.html`: the legacy vanilla-JS dashboard at `/`. It's superseded by `frontend/`.
- `frontend/`: Next.js 16 (App Router) static export with `basePath: /chessapp`. **Read `frontend/AGENTS.md` and `node_modules/next/dist/docs/` before changing Next APIs.** `cacheComponents` and PPR are off because they break `output: "export"`.
  - Pages: `/` (search), `/player?u=&tab=`, `/game?id=&ply=&u=`. Query-param routes read `useSearchParams` inside a `<Suspense>` boundary. localStorage readers use `use(browser())`.
  - Data: `src/lib/api.ts` (typed client, TanStack Query; `NEXT_PUBLIC_API_URL`). `SyncBar` polls the queue status and refreshes stats as games finish.
  - Design: shares maxwellrobbins.com's type (Archivo, Inter, JetBrains Mono) and layout grammar, but has its own palette in `src/app/globals.css`: dark-first green felt with a brass accent, and cream light mode opt-in via `data-theme="light"`. The home hero is a three.js king (`HeroKingScene.tsx`, loaded client-only via `HeroPiece.tsx` with an SVG fallback) from `public/models/kings.glb`, the Poly Haven CC0 chess set trimmed by `scripts/prepare-king.mjs`. The piece only spins on Y and is grounded by measuring its bounding box; intro, parallax and scroll move the camera, never the piece. Build public-file URLs with `asset()` from `src/lib/paths.ts` (basePath). Chart series colors were validated with the dataviz palette script. Keep one y-axis per chart, and keep text in ink colors (color dots carry the meaning).
  - Commands (in `frontend/`): `NEXT_PUBLIC_API_URL=http://127.0.0.1:8000 npm run dev` → http://localhost:3000/chessapp. Also `npm run build` (writes `out/`), `npx tsc --noEmit`, and `npx eslint src`.
  - Deploy: `.github/workflows/pages.yml` publishes `frontend/out` to GitHub Pages.

## Conventions and gotchas
- Config comes from env vars, which `.env` loads locally: `DATABASE_URL` (SQLite by default; `postgres://` URLs are rewritten to `postgresql+psycopg://`), `STOCKFISH_PATH`, `ANALYSIS_DEPTH` (12 locally, 10 in Docker), `ANALYSIS_WORKERS`, `MAX_IMPORT`, `ALLOWED_ORIGINS`, and `RUN_WORKER` (set to `0` to skip the worker; the tests do this).
- Tests use a temp SQLite DB set up in `tests/conftest.py`. Env vars must be set before `app` is imported.
- Chess.com API: send a descriptive `User-Agent` and make requests one at a time (parallel calls get rate-limited).
- `MoveAnalysis.eval_before/eval_after` are from the *mover's* point of view (`score.pov(board.turn).score(mate_score=10000)`; mate in N = ±(10000−N)). Use `is_player` to select the analyzed player's moves; for a White-POV graph, negate Black's moves.
- Classify moves by the drop in win probability (Lichess formula), not raw centipawn loss. Use fixed engine limits so analysis is reproducible.
- Alembic uses `render_as_batch=True`, because SQLite can't ALTER columns.
