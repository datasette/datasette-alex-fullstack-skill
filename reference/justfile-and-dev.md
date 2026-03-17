# Justfile & Development Workflow

## Justfile Template

```justfile
# === Type Generation ===

# Generate TypeScript types from router's OpenAPI spec
types-routes:
  uv run python -c 'from datasette_{name}.router import router; import json; print(json.dumps(router.openapi_document_json()))' \
    | npx --prefix frontend openapi-typescript > frontend/api.d.ts

# Generate TypeScript types from Pydantic page data models
types-pagedata:
  uv run scripts/typegen-pagedata.py
  for f in frontend/src/page_data/*_schema.json; do \
    npx --prefix frontend json2ts "$$f" > "$${f%_schema.json}.types.ts"; \
  done

# Generate all types
types:
  just types-routes
  just types-pagedata

# Watch Python files and regenerate types on change
types-watch:
  watchexec -e py --clear -- just types

# === Frontend ===

# Build frontend for production
frontend *flags:
  npm run build --prefix frontend {{flags}}

# Start Vite dev server (HMR)
frontend-dev *flags:
  npm run dev --prefix frontend -- --port 51XX {{flags}}

# === Formatting ===

format-backend *flags:
  uv run ruff format {{flags}}

format-backend-check *flags:
  uv run ruff format --check {{flags}}

format-frontend *flags:
  npm run format --prefix frontend {{flags}}

format-frontend-check *flags:
  npm run format:check --prefix frontend {{flags}}

format:
  just format-backend
  just format-frontend

format-check:
  just format-backend-check
  just format-frontend-check

# === Type Checking ===

check-backend:
  uvx ty check

check-frontend:
  npm run check --prefix frontend

check:
  just check-backend
  just check-frontend

# === Development ===

# Run Datasette dev server
dev *flags:
  DATASETTE_SECRET=abc123 uv run datasette -p 80XX tmp.db {{flags}}

# Run Datasette with Vite HMR (auto-restarts on Python/HTML changes)
dev-with-hmr *flags:
  DATASETTE_{NAME_UPPER}_VITE_PATH=http://localhost:51XX/ \
  watchexec --stop-signal SIGKILL -e py,html --ignore '*.db' --restart --clear -- \
    just dev {{flags}}
```

## Development Workflow

### First-time setup

```bash
# Install Python dependencies
uv sync

# Install frontend dependencies
npm install --prefix frontend

# Generate types
just types

# Build frontend
just frontend
```

### Day-to-day development (3 terminals)

```bash
# Terminal 1: Vite dev server (HMR for frontend)
just frontend-dev

# Terminal 2: Datasette with HMR (auto-restarts on Python changes)
just dev-with-hmr

# Terminal 3: Type generation watcher (regenerates types on Python changes)
just types-watch
```

### After changing Pydantic models or route signatures

```bash
just types
```

This regenerates both `api.d.ts` (from OpenAPI) and `*.types.ts` (from page data schemas).

### Before committing

```bash
just format
just check
uv run pytest
```

## Port Conventions

Each plugin uses unique ports to allow running multiple plugins simultaneously:

| Plugin | Datasette Port | Vite Port |
|--------|---------------|-----------|
| datasette-libfec | 8004 | 5177 |
| datasette-scribe | 8005 | 5178 |
| datasette-alerts | 7006 | 5179 |
| new plugin | 80XX | 51XX |

Pick unused ports for new plugins.
