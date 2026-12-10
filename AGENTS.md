# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

Car listing aggregator across 10 sources, priced against real sold comps. A zero-dependency Node server (`server.mjs`) and a browser build share one query engine, `public/engine.mjs`. Data lives in `data/listings.json` and `data/sold.json`; collectors are in `scraper/`.

- Source: https://github.com/nirholas/carbide
- Primary language: JavaScript

## Repository layout

- `server.mjs`: dev server and JSON API
- `build.mjs`: assembles the static site into `dist/`
- `public/`: `index.html` single-file frontend and `engine.mjs` query engine
- `data/`: normalized listings and sold records (snapshots)
- `scraper/`: Playwright collectors
- `plugins/carbide/`: Claude Code plugin with the `car-price-comps` skill
- `research/`: notes from reachability testing
- `HANDOFF.md`: build history and open work

## Setup

There are no runtime dependencies, so there is nothing to install. Node `^22.20.0 || >=24.5.0` is required. Only the collectors in `scraper/` import a package (`playwright`), which you install on demand with `npm install playwright`.

## Commands

| Task | Command |
|---|---|
| start | `npm start` (dev server and JSON API on port 4173, `PORT` overrides) |
| build | `npm run build` (static site into `dist/`) |
| probe | `npm run probe` (reachability check of listing sites, needs `playwright`) |

There is no test suite or linter. After a change, run `npm start`, check the startup log counts (2118 listings, 10 sources, 169 sold records) and query `/api/comps?model=i8`.

## Conventions

- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/carbide/issues
- Questions and ideas: https://github.com/nirholas/carbide/discussions
- Security issues: report privately at https://github.com/nirholas/carbide/security/advisories/new, never in a public issue.
