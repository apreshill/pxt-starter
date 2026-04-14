---
name: pixeltable-starter
description: >-
  Guides changes in the Pixeltable Starter Kit repo (FastAPI backend, React
  frontend, setup_pixeltable schema). Use when modifying backend/routers,
  setup_pixeltable.py, Pixeltable tables/views/UDFs, or the Data/Search/Agent
  UI; when adding features to the template; or when the user mentions this
  codebase’s architecture or deployment layout.
---

# Pixeltable Starter Kit (this repo)

## Read first

1. [AGENTS.md](../../AGENTS.md) at the repository root — architecture, conventions, and file map.
2. [backend/setup_pixeltable.py](../../backend/setup_pixeltable.py) — schema, views, embedding indexes, agent pipeline.
3. [backend/models.py](../../backend/models.py) and [frontend/src/types/index.ts](../../frontend/src/types/index.ts) — keep API shapes aligned.

## Non-negotiables

- Pixeltable is the data layer: no ORM or direct Postgres client for app data; express logic with tables, computed columns, and `@pxt.udf` / `@pxt.query` as in AGENTS.md.
- FastAPI route handlers for Pixeltable work should stay **`def`**, not `async def`, so the event loop is not blocked.
- Schema changes: edit `setup_pixeltable.py`, then re-run `python setup_pixeltable.py` as documented in AGENTS.md (resets depend on project env flags).

## Typical change paths

| Change | Where |
|--------|--------|
| New media type or pipeline step | `setup_pixeltable.py`, then Pydantic models + router + types |
| New API response shape | `models.py`, router `response_model=`, `frontend` types + `api.ts` |
| Agent tools or prompts | `functions.py`, `setup_pixeltable.py` (`pxt.tools` / computed columns) |

## Optional deep dives

- Upstream Pixeltable SDK context: [pixeltable/AGENTS.md](https://github.com/pixeltable/pixeltable/blob/main/AGENTS.md)
