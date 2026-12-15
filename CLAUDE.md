<!--
SPDX-FileCopyrightText: Copyright (c) 2026, NVIDIA CORPORATION & AFFILIATES.
All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# Auto-Ontology

Full-stack repo: Next.js frontend (`/frontend`) + FastAPI backend (`/auto_ontology`).

This file is for **Auto-Ontology maintainers**. User/partner agent skills live in
`skills/` — start at [`AGENTS.md`](./AGENTS.md).

## Dev Commands

Backend commands run from the repo root:

| Command | Description |
|---|---|
| `uv run uvicorn auto_ontology.server.__main__:create_app --factory --reload --host 127.0.0.1 --port 3001` | Start FastAPI on :3001 with hot reload |
| `uv run python -m auto_ontology.server` | Start FastAPI on :3001 without reload (what the container runs) |
| `uv run python -m auto_ontology.ingestion_service` | Start the ingestion service on :3002 |

The app factory is `create_app()` in `auto_ontology/server/__main__.py` — there is no
`auto_ontology/server/main.py`.

## Frontend Rules

In [`frontend/CLAUDE.md`](./frontend/CLAUDE.md), loaded when working under `frontend/`.

## Backend Rules

- **The store is Postgres.** `auto_ontology/dal/` queries it with SQLAlchemy Core (no ORM); `auto_ontology/dal/schema.py` is the single source of truth for the schema and `auto_ontology/dal/session.py` owns the pooled engine. Schema changes go through Alembic — `uv run alembic revision --autogenerate -m "..."` — never by hand-editing a migration that has been applied. Several column types and constraints are deliberate and non-obvious — read the comments in `schema.py` before changing a table.
- **Formatting/Linting**: Run `uv run ruff check auto_ontology/` and `uv run ruff format auto_ontology/` from repo root before committing.
- **Dependencies**: Managed with `uv`. Add dependencies via `uv add`, not pip. Do not edit `pyproject.toml` manually for deps.
- **API prefix**: All routes under `/api/`. Routes live in `auto_ontology/server/datasources/router.py`, orchestration in `auto_ontology/server/datasources/service.py`.
- **Type hints**: Required on all function signatures.
- **Exception handlers**: Use plain `def` (not `async def`) for `@app.exception_handler` functions. They perform no async I/O, so synchronous handlers are preferred.
- **Blocking proxy I/O**: The semantic reset route uses plain `def` so FastAPI dispatches its synchronous ingestion-service HTTP request to a worker thread, not the event loop. Keep that dispatch when modifying the route; scoped and unscoped resets still return the same 202 response.

## Git

- Work on your development branch (Claude Code: `claude-dev01`), never on `main`.
- Commit messages: concise imperative style, ending with a `Co-Authored-By:` trailer that names the model that wrote the commit. `auto-pr.yml` reads the trailer to name the model on the pull request; without it the pull request says "unknown model".
- Sign off every commit (`git commit -s`). The `DCO` check fails a branch if any commit it adds to `main` lacks a `Signed-off-by:` trailer. The check skips merge commits and commits whose author email is a `[bot]@users.noreply.github.com` address, so it does not guarantee a sign-off on every commit.

### Pull requests

**Never open a pull request yourself.** Push the branch, and
`.github/workflows/auto-pr.yml` opens the pull request to `main` as
`github-actions[bot]`. Your `gh` and `git` are logged in as the repository's
owner, so a pull request you open is authored by the owner, and GitHub does not
let an author approve their own pull request. That rules out `gh pr create`,
the REST and GraphQL calls, the button on github.com, and any skill or command
that opens one (`/ship`, `/commit-push-pr`). Never merge, approve, enable
auto-merge or approve waiting workflow runs either: those are the owner's acts.
[`docs/auto-pr-for-coding-agents.md`](./docs/auto-pr-for-coding-agents.md)
explains the flow and how to recover from a pull request opened by mistake. It
was written for the owner's forge repository; where it and this file differ,
this file wins.

1. Run the local checks below.
2. Confirm no pull request is open from the branch:
   `gh api 'repos/reh3376/auto-ontol/pulls?state=open&head=reh3376:<branch>' --jq length`
   prints `0`. Never push to a branch whose pull request is open. The one
   exception, on the owner's word each time: a correcting push to a pull request
   that is not approved and has a failing check.
3. `git push origin <branch>`, and nothing else.
4. Confirm the pull request exists and its author is `github-actions[bot]`
   (`gh api repos/reh3376/auto-ontol/pulls/<n> --jq .user.login`), then replace
   its placeholder body with a summary of the change
   (`gh pr edit <n> --body-file <file>`).
5. **A PR is not done until every check passes.** CI runs on the push, not on
   the pull request, and its checks attach to the branch's head commit. Poll
   `gh pr checks <n>` until none is pending. Report the final state honestly; if
   a check failed, report the cause and wait for the owner's word (step 2).
6. Tell the owner the number and the link. The owner reviews, approves and
   merges, then says "pr N merged". Confirm the merge and fast-forward the
   branch: `git fetch origin && git merge --ff-only origin/main`.

Run these locally first — they are the same gates CI applies, and catching a
failure here costs seconds instead of a CI round-trip:

| Check | Command | Catches |
|---|---|---|
| Ruff | `uv run ruff check auto_ontology/ && uv run ruff format --check auto_ontology/` | Backend lint/format |
| Pytest | `uv run pytest auto_ontology dev_tools -q` | Backend tests |
| OpenAPI | `uv run python -m dev_tools.generate_backend_openapi` | **Stale `docs/openapi/*.json`** |
| Frontend | `cd frontend && npx prettier --check . && pnpm lint && pnpm build` | Format, lint, build |

The OpenAPI one is the easy one to miss: `docs/openapi/backend.json` and
`ingestion.json` are committed, and the spec embeds each route's **docstring**.
Editing a docstring on any `@router` handler — not just changing a signature or
model — makes the committed spec stale and fails "Backend spec is up to date".
Regenerate and commit the result whenever a route's code or docs change.
