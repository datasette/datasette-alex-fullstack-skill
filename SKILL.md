# Datasette Full-Stack Plugin Skill

Build full-stack Datasette plugins with a Svelte 5 + TypeScript frontend, full client/server type safety, and a standardized project layout.

## Architecture Overview

A full-stack datasette plugin combines:
- **Backend**: Python datasette plugin with `datasette-plugin-router` for routing and Pydantic for data contracts
- **Frontend**: Svelte 5 (runes) + TypeScript, built with Vite, served via `datasette-vite`
- **Type Safety**: Two pipelines connect Python types to TypeScript (see below)
- **Database**: `sqlite-migrate` for internal.db schema management
- **Dev Tooling**: Justfile recipes, HMR, `watchexec` for auto-restart

## Core Dependencies

**Python**: `datasette>=1.0a23`, `datasette-plugin-router>=0.0.1a2`, `datasette-vite>=0.0.1a3`, `pydantic>=2`, `python-ulid>=3`, `sqlite-migrate>=0.1b0`, `sqlite-utils>=3.38`

**Node**: `svelte ^5.43.8`, `vite ^7.2.4`, `@sveltejs/vite-plugin-svelte ^6.2.1`, `openapi-fetch ^0.17.0`, `openapi-typescript ^7.13.0`, `json-schema-to-typescript ^15.0.4`, `typescript ~5.9.3`, `svelte-check`, `prettier`, `prettier-plugin-svelte`

## Type Safety: Two Pipelines

### 1. Page Data Pipeline (initial render)
```
Pydantic model → JSON Schema → TypeScript interface → loadPageData<T>()
```
Server renders page data as JSON in a `<script id="pageData">` tag. Frontend loads it with full typing.

### 2. API Pipeline (runtime calls)
```
Route decorators + Pydantic models → OpenAPI spec → TypeScript paths → openapi-fetch client
```
`openapi-fetch` provides fully typed `client.GET()` / `client.POST()` calls.

Both pipelines are regenerated with `just types`. See `reference/type-safety-pipeline.md` for full details.

## Key Patterns

### Single Base Template
Every page uses **one template** (`{name}_base.html`):
```html
{% extends "base.html" %}
{% block extra_head %}
  {{ datasette_{name}_vite_entry(entrypoint) | safe }}
  <script type="application/json" id="pageData">{{ page_data | tojson }}</script>
{% endblock %}
{% block content %}<div id="app-root"></div>{% endblock %}
```
Different pages get different `entrypoint` and `page_data` values from the route handler.

### Shared Router + Permission Decorator
One `Router()` instance in `router.py`, imported by all route modules:
```python
router = Router()

@router.GET("/(?P<database>[^/]+)/-/{name}$")
@check_permission()
async def page(datasette, request, database: str):
    ...

@router.POST("/(?P<database>[^/]+)/-/api/{name}/create$", output=ResponseModel)
@check_permission()
async def api_create(datasette, request, database: str, body: Annotated[RequestModel, Body()]):
    ...
```

### Multi-Entry-Point Vite Build
Each page has its own entry point (`src/pages/{page}/index.ts`) that mounts a Svelte component to `#app-root`. Vite builds separate bundles per page, keeping page loads fast.

### Content Scripts (injecting into existing Datasette pages)
If your plugin needs to inject JS/CSS into *existing* Datasette pages (rather than owning the full template), use `vite_js_urls()` and `vite_css_urls()` instead of `vite_entry()`. These return structured data for Datasette's `extra_js_urls` and `extra_css_urls` hooks:

```python
from datasette import hookimpl
from datasette_vite import vite_js_urls, vite_css_urls

VITE_DEV_PATH = os.environ.get("VITE_DEV_PATH")

@hookimpl
def extra_js_urls(datasette):
    return vite_js_urls(
        datasette=datasette,
        entrypoint="src/main.ts",
        plugin_package="my_datasette_plugin",
        vite_dev_path=VITE_DEV_PATH,
    )

@hookimpl
def extra_css_urls(datasette):
    return vite_css_urls(
        datasette=datasette,
        entrypoint="src/main.ts",
        plugin_package="my_datasette_plugin",
        vite_dev_path=VITE_DEV_PATH,
    )
```

`vite_js_urls()` returns `[{"url": "...", "module": True}]` dicts. In dev mode it includes the Vite client script; in prod mode it resolves hashed filenames from the manifest. `vite_css_urls()` returns CSS URL strings (empty list in dev mode since Vite injects CSS via JS).

### Svelte 5 Runes (not Svelte 4)
Use `$state()`, `$derived()`, `$effect()`, `$props()` — not `export let`, `$:`, or `onMount`.

### Internal DB Migrations
```python
internal_migrations = Migrations("datasette-{name}.internal")

@internal_migrations()
def m001_initial(db: Database):
    db.executescript("CREATE TABLE ...")
```
Applied in the `startup` hook via `datasette.get_internal_database().execute_write_fn(migrate)`.

## Adding a New Page (Checklist)

1. **Pydantic model** in `page_data.py` — add to `__exports__`
2. **Route handler** in `routes/pages.py` — render template with `entrypoint` + `page_data.model_dump()`
3. **Vite entry** in `vite.config.ts` → `rollupOptions.input`
4. **Entry point** `frontend/src/pages/{page}/index.ts` — mount component
5. **Svelte component** `frontend/src/pages/{page}/{Page}Page.svelte`
6. Run `just types` to generate TypeScript types

## Adding a New API Endpoint (Checklist)

1. **Request/Response models** in `page_data.py` (or in the route file)
2. **Route handler** in `routes/api.py` — `@router.POST(path, output=ResponseModel)` with `body: Annotated[RequestModel, Body()]`
3. Run `just types-routes` to regenerate `api.d.ts`
4. **Call from frontend** using `client.POST(path, { params, body })`

## Justfile Recipes

| Recipe | What it does |
|--------|-------------|
| `just types` | Regenerate all TypeScript types from Python |
| `just types-routes` | Regenerate `api.d.ts` from OpenAPI |
| `just types-pagedata` | Regenerate page data TypeScript types |
| `just types-watch` | Watch Python files, auto-regenerate types |
| `just frontend` | Build frontend for production |
| `just frontend-dev` | Start Vite dev server (HMR) |
| `just dev` | Run Datasette dev server |
| `just dev-with-hmr` | Datasette + Vite HMR (auto-restart on .py changes) |
| `just format` | Format backend (ruff) + frontend (prettier) |
| `just check` | Type-check backend (ty) + frontend (svelte-check + tsc) |

## Development (3 terminals)

```bash
just frontend-dev     # Terminal 1: Vite HMR
just dev-with-hmr     # Terminal 2: Datasette (restarts on Python changes)
just types-watch      # Terminal 3: Type regeneration
```

## Reference Files

For full boilerplate code templates, see:
- `reference/project-structure.md` — complete file tree
- `reference/backend-boilerplate.md` — all Python files with code
- `reference/frontend-boilerplate.md` — all frontend files with code
- `reference/justfile-and-dev.md` — Justfile template and dev workflow
- `reference/type-safety-pipeline.md` — detailed type generation explanation
- `reference/claude-md-template.md` — CLAUDE.md template for the generated plugin

## Quick Start: Scaffolding a New Plugin

To create `datasette-{name}` from scratch:

1. Create the project directory and `pyproject.toml` (see `reference/backend-boilerplate.md`)
2. Create the Python package: `__init__.py`, `router.py`, `page_data.py`, `internal_migrations.py`, `internal_db.py`, `routes/pages.py`, `routes/api.py`
3. Create the template: `templates/{name}_base.html`
4. Create `frontend/` with `package.json`, `vite.config.ts`, `svelte.config.js`, tsconfigs
5. Create `frontend/src/page_data/load.ts` and `frontend/src/store.svelte.ts`
6. Create first page: `frontend/src/pages/index/index.ts` + `IndexPage.svelte`
7. Create `scripts/typegen-pagedata.py` and `Justfile`
8. Create `CLAUDE.md` (see `reference/claude-md-template.md`) and symlink: `ln -s CLAUDE.md AGENTS.md`
9. Run: `uv sync && npm install --prefix frontend && just types && just frontend`
10. Test: `just dev` and visit `http://localhost:80XX/tmp/-/{name}`
