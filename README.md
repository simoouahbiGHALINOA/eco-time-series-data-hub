# ECO-SYS Time Series Data Hub

> A local starter for Time Series Data Hub in analytics and data systems.

## What this repository is for

This repository is the ECO-SYS starting point for **Time Series Data Hub**. Its focus is turning numeric samples into compact, testable metrics summaries. Use it to explore the problem area, add domain rules, and validate changes locally.

## What it can do today

The demo calculates count, minimum, maximum, and mean for fixed sample values. It does not connect to a database or ingest live telemetry.

## What you will find

- `src/core.js` — tested domain helpers for the analytics demo.
- `server.mjs` — a small Node.js HTTP server with a browser UI and JSON endpoints.
- `public/` — the local interface and its styles.
- `test/core.test.js` — unit and HTTP tests.
- `docs/` — architecture and development notes.
- `.github/workflows/ci.yml` — install, lint, build, and test checks.

## What solution you get

A dependency-free baseline for metric validation and summary logic, with tests for empty and invalid inputs.

The local app exposes `GET /api/health` for readiness and `GET /api/demo` for the deterministic example. The browser button runs that same example.

## Run it

Requirements: Node.js 22+ and npm 10+.

```sh
npm ci
npm run dev
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173).

Run the checks before changing or sharing the starter:

```sh
npm run lint
npm run build
npm test
```

## Next steps

Add explicit data schemas, time windows, and source adapters before using production telemetry.

## Scope

This is a functional starter, not a production-ready platform. It uses no external services, credentials, database, or hardware. Add integrations only with explicit configuration, tests, and operational documentation.
