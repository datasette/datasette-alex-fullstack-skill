# Backend Boilerplate

## pyproject.toml

```toml
[project]
name = "datasette-{name}"
version = "0.1a1"
description = "TODO"
readme = "README.md"
license = { text = "Apache-2.0" }
requires-python = ">=3.10"
dependencies = [
    "datasette>=1.0a23",
    "datasette-plugin-router>=0.0.1a2",
    "datasette-vite>=0.0.1a3",
    "pydantic>=2",
    "python-ulid>=3",
    "sqlite-migrate>=0.1b0",
    "sqlite-utils>=3.38",
]

[dependency-groups]
dev = ["pytest", "pytest-asyncio", "ruff>=0.15.0"]

[project.entry-points.datasette]
{name} = "datasette_{name}"

[tool.setuptools.package-data]
datasette_{name} = ["static/**/*", "templates/*", "manifest.json"]

[tool.setuptools.packages.find]
exclude = ["frontend"]

[tool.pytest.ini_options]
asyncio_mode = "strict"
asyncio_default_fixture_loop_scope = "function"
```

## `datasette_{name}/__init__.py`

```python
import os
from datasette import hookimpl
from datasette_vite import vite_entry
from sqlite_utils import Database as SqliteUtilsDatabase

from .router import router
from .internal_migrations import internal_migrations

# Import route modules to trigger registration on the shared router
from .routes import pages, api
_ = (pages, api)

ACCESS_ACTION = "datasette-{name}-access"


@hookimpl
def register_routes():
    return router.routes()


@hookimpl
def extra_template_vars(datasette):
    entry = vite_entry(
        datasette=datasette,
        plugin_package="datasette_{name}",
        vite_dev_path=os.environ.get("DATASETTE_{NAME_UPPER}_VITE_PATH"),
    )
    return {"datasette_{name}_vite_entry": entry}


@hookimpl
def register_actions(datasette):
    return [
        {"name": ACCESS_ACTION, "description": "Access datasette-{name}"},
    ]


@hookimpl
async def startup(datasette):
    def migrate(connection):
        db = SqliteUtilsDatabase(connection)
        internal_migrations.apply(db)

    await datasette.get_internal_database().execute_write_fn(migrate)


@hookimpl
def database_actions(datasette, actor, database):
    async def inner():
        if await datasette.allowed(action=ACCESS_ACTION, actor=actor):
            return [
                {
                    "href": datasette.urls.path(f"/{database}/-/{name}"),
                    "label": "{Name}",
                }
            ]
    return inner
```

## `datasette_{name}/router.py`

```python
from functools import wraps
from datasette_plugin_router import Router

router = Router()

ACCESS_ACTION = "datasette-{name}-access"


def check_permission():
    """Decorator: requires ACCESS_ACTION permission."""
    def decorator(func):
        @wraps(func)
        async def wrapper(datasette, request, **kwargs):
            from datasette.utils import Forbidden
            result = await datasette.allowed(
                action=ACCESS_ACTION, actor=request.actor
            )
            if not result:
                raise Forbidden("Permission denied")
            return await func(datasette=datasette, request=request, **kwargs)
        return wrapper
    return decorator
```

## `datasette_{name}/page_data.py`

```python
from pydantic import BaseModel


class IndexPageData(BaseModel):
    database_name: str
    # Add page-specific fields here


# List all page data models for typegen export
__exports__ = [IndexPageData]
```

## `datasette_{name}/internal_migrations.py`

```python
from sqlite_utils import Database
from sqlite_migrate import Migrations

internal_migrations = Migrations("datasette-{name}.internal")


@internal_migrations()
def m001_initial(db: Database):
    db.executescript("""
        CREATE TABLE datasette_{name}_items (
            id TEXT PRIMARY KEY,
            database_name TEXT NOT NULL,
            actor_id TEXT NOT NULL,
            created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%f', 'now')),
            updated_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%f', 'now'))
        );
    """)
```

## `datasette_{name}/internal_db.py`

```python
from python_ulid import ULID
from .page_data import IndexPageData  # or other models


class InternalDB:
    def __init__(self, internal_db):
        self.db = internal_db

    async def create_item(self, database_name: str, actor_id: str, **kwargs):
        def write(conn):
            item_id = str(ULID())
            conn.execute(
                "INSERT INTO datasette_{name}_items (id, database_name, actor_id) VALUES (?, ?, ?)",
                [item_id, database_name, actor_id],
            )
            return item_id
        return await self.db.execute_write_fn(write)

    async def get_item(self, item_id: str):
        def read(conn):
            row = conn.execute(
                "SELECT * FROM datasette_{name}_items WHERE id = ?", [item_id]
            ).fetchone()
            return dict(row) if row else None
        return await self.db.execute_write_fn(read)
```

Note: Even read operations use `execute_write_fn()` on the internal database for proper transaction handling.

## `datasette_{name}/routes/pages.py`

```python
from datasette import Response
from ..router import router, check_permission
from ..page_data import IndexPageData


@router.GET("/(?P<database>[^/]+)/-/{name}$")
@check_permission()
async def index_page(datasette, request, database: str):
    page_data = IndexPageData(database_name=database)

    return Response.html(
        await datasette.render_template(
            "{name}_base.html",
            {
                "page_title": "{Name}",
                "entrypoint": "src/pages/index/index.ts",
                "page_data": page_data.model_dump(),
            },
        )
    )
```

## `datasette_{name}/routes/api.py`

```python
from typing import Annotated
from datasette import Response
from datasette_plugin_router import Body
from pydantic import BaseModel

from ..router import router, check_permission


class CreateItemRequest(BaseModel):
    title: str


class CreateItemResponse(BaseModel):
    id: str


@router.POST("/(?P<database>[^/]+)/-/api/{name}/create$", output=CreateItemResponse)
@check_permission()
async def api_create(
    datasette, request, database: str,
    body: Annotated[CreateItemRequest, Body()]
):
    # ... create item
    return Response.json({"id": item_id})
```

## `datasette_{name}/templates/{name}_base.html`

```html
{% extends "base.html" %}

{% block extra_head %}
  {{ datasette_{name}_vite_entry(entrypoint) | safe }}
  <script type="application/json" id="pageData">{{ page_data | tojson }}</script>
{% endblock %}

{% block content %}
  <div id="app-root"></div>
{% endblock %}
```

This is the **only** template needed. Every page uses the same template with different `entrypoint` and `page_data` values. The Svelte app mounts to `#app-root` and reads page data from the embedded JSON.

## `scripts/typegen-pagedata.py`

```python
#!/usr/bin/env python3
"""Export Pydantic page data models as JSON Schema for TypeScript generation."""
import json
from pathlib import Path
from datasette_{name}.page_data import __exports__

for model in __exports__:
    out = Path("frontend/src/page_data") / f"{model.__name__}_schema.json"
    out.write_text(json.dumps(model.model_json_schema(), indent=2))
    print(f"Wrote {out}")
```

## `tests/test_{name}.py`

```python
from datasette.app import Datasette
import pytest


@pytest.mark.asyncio
async def test_plugin_is_installed():
    datasette = Datasette(memory=True)
    response = await datasette.client.get("/-/plugins.json")
    assert response.status_code == 200
    installed_plugins = {p["name"] for p in response.json()}
    assert "datasette-{name}" in installed_plugins
```
