# Stock Market Platform

A full-stack paper-trading app: React frontend, Express/Node backend,
PostgreSQL for storage. Users register, browse stocks, place buy/sell
orders, hold a portfolio, and watch a background bot generate market
activity.

## Running it

### With Docker (recommended)

```
docker compose up --build
```

This builds and starts three containers:

- `db` — Postgres 16, seeded automatically from `backend/DDL.sql` (schema),
  `backend/data.sql` (users/stocks), and `backend/insert_holdings.sql`
  (starting portfolios), in that order.
- `backend` — the Express API, on `:4000`.
- `frontend` — the React app, built and served via nginx, on `:3000`.

Visit `http://localhost:3000`.

### Without Docker

```
# once: create a local Postgres role/db matching backend/.env.example,
# then load the schema + seed data
psql -U test -d project -f backend/DDL.sql
psql -U test -d project -f backend/data.sql
psql -U test -d project -f backend/insert_holdings.sql

cd backend && cp .env.example .env && npm install && node app.js
cd ../frontend && npm install && npm start
```

## Architecture notes

**Config is environment-driven, not hardcoded.** `backend/app.js` used to
have the DB user/password, session secret, and CORS origin hardcoded. They
now come from `process.env` (see `backend/.env.example`), with the old
values as defaults so nothing breaks if `.env` is missing. This is what
lets the same image run against a laptop's local Postgres or the `db`
container without a code change — one image, many environments, config
supplied at deploy time.

**Rate limiting on the API.** `express-rate-limit` caps general API
traffic (300 req/15min per IP) and applies a much tighter limit to
`/login` and `/register` (20/15min) to slow down credential stuffing and
brute-force attempts. This is table-stakes for anything with a login
form; without it, someone can script through the password space against
your DB pool. This is a simple in-process limiter (fine for one instance)
— running behind multiple backend replicas would need the counters kept
somewhere shared (e.g. Redis) instead.

**Containerized with a real init order.** Postgres's official image runs
every `*.sql`/`*.sh` file placed in `docker-entrypoint-initdb.d/` in
filename-sorted order on first boot. The compose file mounts the three
SQL files with numeric prefixes (`01-schema`, `02-data`, `03-holdings`) so
the dependency order (schema before data before holdings, since holdings
has foreign keys into stocks/users) is guaranteed by the mount name, not
by hoping the source filenames sort correctly on their own.

**The frontend build is a separate stage from what ships.** `npm run
build` needs the whole `node_modules` toolchain (webpack, babel, ESLint);
the actual served bytes are static JS/CSS/HTML. The Dockerfile builds in
one stage (`node:22-alpine`) and copies just `build/` into a second,
much smaller `nginx:alpine` stage — the final image doesn't carry any of
the Node toolchain that produced it.

## A schema mismatch worth knowing about

The repo has **two different `DDL.sql` files** that describe two
different schemas:

- `DDL.sql` (repo root) — an earlier, more "textbook-complete" design
  (separate `user_balances`, `user_holdings`, `watchlists`/
  `watchlist_items`, a `portfolio_summary` view, etc.).
- `backend/DDL.sql` — what `app.js` actually queries against: `holdings`,
  `personal_information`, `wallet_transactions`, `stock_price_history`,
  a `count` column on `stocks`, and so on.

They're not two versions of the same thing — table names and columns
differ in ways that aren't reconcilable by a rename. `docker-compose.yml`
intentionally loads `backend/DDL.sql`; loading the root one instead would
make registration, holdings, and the top-stocks endpoint fail with "column
does not exist" errors, because those endpoints depend on schema pieces
only `backend/DDL.sql` has. The root file is stale — worth deleting or
reconciling in a follow-up, but left alone here since removing it wasn't
what was asked.

## What's next (ideas, not started)

- **Caching** for read-heavy endpoints like `/api/stocks/all` and
  `/api/stocks/top` (Redis, with invalidation when the bot updates a
  price) — the natural next "real infra" step once read traffic matters.
- **A queue** for order matching instead of doing it inline in the
  request handler, so a burst of orders doesn't block the event loop.
- **Structured logging + a health-check endpoint**, so the container
  orchestrator (or a human) can tell "the process is up" apart from "the
  process can reach Postgres."
