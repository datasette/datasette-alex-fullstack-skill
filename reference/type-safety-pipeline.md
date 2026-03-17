# Type Safety Pipeline

This is the key architectural innovation: **full type safety from Python to TypeScript** via two pipelines.

## Pipeline 1: Page Data (Server-Rendered Data)

For data embedded in the HTML page on initial render:

```
Python Pydantic Model
    → JSON Schema (via model_json_schema())
    → TypeScript interface (via json-schema-to-typescript)
    → Used with loadPageData<T>() in Svelte
```

### Flow in detail

1. **Define Pydantic model** (`page_data.py`):
   ```python
   class ItemDetailPageData(BaseModel):
       database_name: str
       item_id: str
       title: str
       entries: list[Entry] = []
       can_edit: bool = False

   __exports__ = [ItemDetailPageData]
   ```

2. **Render in route handler** (`routes/pages.py`):
   ```python
   page_data = ItemDetailPageData(database_name=database, item_id=item_id, ...)
   return Response.html(
       await datasette.render_template(
           "{name}_base.html",
           {
               "entrypoint": "src/pages/item_detail/index.ts",
               "page_data": page_data.model_dump(),  # dict, NOT model_dump_json()
           },
       )
   )
   ```

3. **Embedded in HTML** (`{name}_base.html`):
   ```html
   <script type="application/json" id="pageData">{{ page_data | tojson }}</script>
   ```

4. **Generate schema** (`just types-pagedata`):
   ```bash
   uv run scripts/typegen-pagedata.py
   # Writes frontend/src/page_data/ItemDetailPageData_schema.json
   ```

5. **Generate TypeScript** (via json2ts or Vite plugin):
   ```bash
   npx json2ts ItemDetailPageData_schema.json > ItemDetailPageData.types.ts
   ```

6. **Use in Svelte** (typed):
   ```typescript
   import type { ItemDetailPageData } from "../../page_data/ItemDetailPageData.types.ts";
   const pageData = loadPageData<ItemDetailPageData>();
   // pageData.title, pageData.entries, etc. are fully typed
   ```

## Pipeline 2: API Routes (Client-Server Communication)

For runtime API calls between frontend and backend:

```
Python route decorators + Pydantic models
    → OpenAPI JSON document (via router.openapi_document_json())
    → TypeScript paths type (via openapi-typescript)
    → Used with openapi-fetch createClient<paths>() in Svelte
```

### Flow in detail

1. **Define API route with types** (`routes/api.py`):
   ```python
   class CreateItemRequest(BaseModel):
       title: str
       description: str = ""

   class CreateItemResponse(BaseModel):
       id: str

   @router.POST("/{database}/-/api/{name}/create$", output=CreateItemResponse)
   @check_permission()
   async def api_create(
       datasette, request, database: str,
       body: Annotated[CreateItemRequest, Body()]
   ):
       # body is validated and typed
       return Response.json({"id": new_id})
   ```

2. **Generate OpenAPI types** (`just types-routes`):
   ```bash
   uv run python -c 'from datasette_{name}.router import router; ...' \
     | npx openapi-typescript > frontend/api.d.ts
   ```

3. **Use in Svelte** (typed API calls):
   ```typescript
   import createClient from "openapi-fetch";
   import type { paths } from "../../../api.d.ts";

   const client = createClient<paths>({ baseUrl: "/" });

   // Fully typed: request body, response, and path parameters
   const { data, error } = await client.POST(
     "/{database}/-/api/{name}/create",
     {
       params: { path: { database: pageData.database_name } },
       body: { title: "New Item", description: "..." },
     }
   );
   // data is typed as CreateItemResponse
   ```

## When to Use Which Pipeline

| Use Case | Pipeline |
|----------|----------|
| Initial page data (on page load) | Page Data (Pipeline 1) |
| User-triggered actions (create, update, delete) | API Routes (Pipeline 2) |
| Data that changes after page load | API Routes (Pipeline 2) |
| Permissions, feature flags, config | Page Data (Pipeline 1) |

## Key Rules

- **`model_dump()`** (dict), NOT `model_dump_json()` (string) when passing to templates -- Jinja's `tojson` filter handles serialization
- **`output=ResponseModel`** on `@router.POST()` decorators enables OpenAPI schema generation
- **`Annotated[RequestModel, Body()]`** on handler params enables request body parsing and OpenAPI input schema
- Always run `just types` after changing Pydantic models or route signatures
