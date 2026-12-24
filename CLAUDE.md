# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Starter Express API (Node.js, CommonJS) for the Claude Code course. It uses an in-memory data store, so data resets when the server restarts. Units after this one build on the same repo.

## Commands

- `npm install` — install dependencies (Node 22 in CI)
- `npm run dev` — start the API with `node --watch` on http://localhost:3000
- `npm start` — start the API without watch mode
- `npm test` — run all tests with `node --test`
- `npm run lint` — run ESLint on the whole project
- Single test: `node --test --test-name-pattern="GET /health"` (matches test names by substring)

CI (`.github/workflows/ci.yml`) runs `npm install`, `npm run lint`, then `npm test`. Run lint and tests before committing.

## Architecture

- `server.js` builds the Express `app`, mounts the routers, and exports `app`. It calls `listen` only when run directly (`require.main === module`), so tests import `app` without opening a port. Keep that guard.
- `routes/` holds one Express router per resource: `users.js` (`/users`) and `health.js` (`/health`). Mount new routers in `server.js`.
- `db/store.js` is the only data access layer. Routes call `store.getAllUsers`, `store.getUserById`, and `store.createUser`. Seed data and the `nextId` counter live there.
- `tests/` uses `node:test` with `assert` and `supertest`. Tests import `app` from `server.js` and call it directly.

## Conventions

- Errors are JSON in the form `{ error: "<message>" }`, with status 400 for bad input and 404 for missing records.
- ESLint allows unused arguments named `_`, `req`, `res`, or `next`. Other unused variables are warnings.
- Config comes from environment variables (`PORT`, default 3000). Real secrets go in `.env`, which is git-ignored. Never commit `.env`; `.env.example` is the template.
