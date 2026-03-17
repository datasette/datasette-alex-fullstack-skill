# CLAUDE.md Template for Full-Stack Datasette Plugins

Every full-stack plugin should have a `CLAUDE.md` (symlinked to `AGENTS.md`) that helps agents understand and work on the codebase. Target 100-160 lines. Here's the template:

---

```markdown
# datasette-{name}

[1-3 sentence description of what the plugin does and its core value.]

## Architecture

- **Backend:** Python, Datasette >=1.0a23, datasette-plugin-router, Pydantic
- **Frontend:** Svelte 5 (runes), TypeScript, Vite, openapi-fetch
- **Database:** sqlite-migrate for internal.db schema management
- **Build:** Just (Justfile), uv (Python), npm (frontend)

## Commands

| Command | What it does |
|---------|-------------|
| `just dev` | Run Datasette dev server on port 80XX |
| `just dev-with-hmr` | Datasette + Vite HMR (restarts on .py/.html changes) |
| `just frontend-dev` | Start Vite dev server on port 51XX |
| `just frontend` | Build frontend for production |
| `just types` | Regenerate all TypeScript types from Python |
| `just types-watch` | Watch .py files, auto-regenerate types |
| `just format` | Format backend (ruff) + frontend (prettier) |
| `just check` | Type-check backend (ty) + frontend (svelte-check) |
| `uv run pytest` | Run Python tests |

## Project Structure

```
datasette_{name}/
├── __init__.py              # Plugin hooks
├── router.py                # Shared Router + permission decorator
├── page_data.py             # Pydantic models (page data + API contracts)
├── internal_db.py           # Database operations wrapper
├── internal_migrations.py   # sqlite-migrate schema
├── routes/
│   ├── pages.py             # Page routes (render HTML)
│   └── api.py               # API routes (return JSON)
└── templates/
    └── {name}_base.html     # Single base template

frontend/src/
├── pages/{page}/index.ts    # Entry points (one per page)
├── pages/{page}/*.svelte    # Page components
├── page_data/load.ts        # loadPageData<T>() helper
├── page_data/*.types.ts     # Generated TypeScript types
├── components/              # Shared components
└── store.svelte.ts          # Global state
```

## Routes

**Pages:**
- `GET /{database}/-/{name}` → Main page (`src/pages/index/index.ts`)
- `GET /{database}/-/{name}/{id}` → Detail page (`src/pages/detail/index.ts`)
[list all page routes]

**API:**
- `POST /{database}/-/api/{name}/create` → Create item
- `POST /{database}/-/api/{name}/{id}/update` → Update item
[list all API routes]

## Page Data Flow

1. Python route builds a Pydantic model (e.g., `IndexPageData`)
2. Passes `page_data.model_dump()` (dict) to template context
3. Template embeds as `<script id="pageData">{{ page_data | tojson }}</script>`
4. Svelte loads via `loadPageData<IndexPageData>()`
5. TypeScript types are generated from Pydantic models via `just types-pagedata`

## API Type Safety

1. Route decorators define `output=ResponseModel` and `body: Annotated[RequestModel, Body()]`
2. `just types-routes` generates `frontend/api.d.ts` from OpenAPI spec
3. Frontend uses `openapi-fetch` with `createClient<paths>()` for typed calls

## Database

**Tables (in internal.db):**
- `datasette_{name}_items` — [description]
[list tables and their purpose]

**Migrations:** `internal_migrations.py` — applied on startup hook.

## Hooks Used

- `register_routes()` — registers all routes from shared router
- `extra_template_vars()` — provides `datasette_{name}_vite_entry()` for templates
- `register_actions()` — defines permission actions
- `database_actions()` — adds menu item to database actions dropdown
- `startup()` — applies internal.db migrations

## Adding a New Page

1. Add Pydantic model to `page_data.py`, add to `__exports__`
2. Add GET route in `routes/pages.py` with `@check_permission()`
3. Add entry to `rollupOptions.input` in `frontend/vite.config.ts`
4. Create `frontend/src/pages/{page}/index.ts` (mounts component)
5. Create `frontend/src/pages/{page}/{Page}Page.svelte`
6. Run `just types`

## Adding a New API Endpoint

1. Add request/response Pydantic models
2. Add route in `routes/api.py` with `output=` and `Body()` annotation
3. Run `just types-routes`
4. Call from frontend with `client.POST()` or `client.GET()`

## Environment Variables

- `DATASETTE_{NAME_UPPER}_VITE_PATH` — Vite dev server URL for HMR (e.g., `http://localhost:51XX/`)
- `DATASETTE_SECRET` — Required for dev server
[list any domain-specific env vars]

## Key Conventions

- **Svelte 5 runes**: Use `$state()`, `$derived()`, `$effect()`, `$props()` — NOT Svelte 4 syntax
- **Permissions**: All routes use `@check_permission()` decorator
- **IDs**: Use `python-ulid` for generating record IDs
- **Internal DB reads**: Use `execute_write_fn()` even for reads (transaction safety)
- **Template**: One template for all pages — different `entrypoint` and `page_data` per route
```

---

## Notes

- **Symlink**: Create both `CLAUDE.md` and `AGENTS.md` as symlinks to the same file: `ln -s CLAUDE.md AGENTS.md`
- **Keep it updated**: When adding routes, pages, or tables, update this file
- **Domain-specific sections**: Add sections for plugin-specific concepts (e.g., notifier system, transcription pipeline) after the standard sections
- **Length target**: 100-160 lines. Enough for an agent to understand the codebase, not so much that it's overwhelming
