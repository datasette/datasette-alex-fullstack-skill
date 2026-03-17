# Frontend Boilerplate

## `frontend/package.json`

```json
{
  "name": "datasette-{name}-frontend",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "check": "svelte-check --tsconfig ./tsconfig.app.json && tsc -p tsconfig.node.json",
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  },
  "devDependencies": {
    "@sveltejs/vite-plugin-svelte": "^6.2.1",
    "prettier": "^3.8.1",
    "prettier-plugin-svelte": "^3.4.1",
    "svelte": "^5.43.8",
    "svelte-check": "^4.3.4",
    "typescript": "~5.9.3",
    "vite": "^7.2.4"
  },
  "dependencies": {
    "json-schema-to-typescript": "^15.0.4",
    "openapi-fetch": "^0.17.0",
    "openapi-typescript": "^7.13.0"
  }
}
```

## `frontend/vite.config.ts`

```typescript
import { defineConfig } from "vite";
import { svelte } from "@sveltejs/vite-plugin-svelte";
import { readFileSync, writeFileSync } from "fs";
import { compile } from "json-schema-to-typescript";
import { glob } from "glob";

// Pick a unique port per plugin (5177=libfec, 5178=scribe, 5179=alerts, etc.)
const DEV_PORT = 51XX;

export default defineConfig({
  server: {
    port: DEV_PORT,
    strictPort: true,
    cors: true,
    hmr: { host: "localhost", port: DEV_PORT, protocol: "ws" },
  },
  plugins: [
    svelte(),
    {
      // Custom plugin: compile page data JSON schemas to TypeScript on change
      name: "page-data-types",
      async buildStart() {
        const files = glob.sync("src/page_data/*_schema.json");
        for (const file of files) {
          const schema = JSON.parse(readFileSync(file, "utf-8"));
          const ts = await compile(schema, "");
          const outFile = file.replace("_schema.json", ".types.ts");
          writeFileSync(outFile, ts);
        }
      },
      async handleHotUpdate({ file, server }) {
        if (!file.endsWith("_schema.json")) return;
        const schema = JSON.parse(readFileSync(file, "utf-8"));
        const ts = await compile(schema, "");
        const outFile = file.replace("_schema.json", ".types.ts");
        writeFileSync(outFile, ts);
        const mod = server.moduleGraph.getModuleById(outFile);
        if (mod) {
          server.moduleGraph.invalidateModule(mod);
          return [mod];
        }
      },
    },
  ],
  build: {
    manifest: "manifest.json",
    outDir: "../datasette_{name}",
    assetsDir: "static/gen",
    rollupOptions: {
      input: {
        // One entry per page
        index: "src/pages/index/index.ts",
        // detail: "src/pages/detail/index.ts",
      },
    },
  },
});
```

## `frontend/svelte.config.js`

```javascript
import { vitePreprocess } from "@sveltejs/vite-plugin-svelte";

export default {
  preprocess: vitePreprocess(),
};
```

## `frontend/tsconfig.app.json`

```json
{
  "extends": "@tsconfig/svelte/tsconfig.json",
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noUncheckedIndexedAccess": true,
    "types": ["svelte", "vite/client"],
    "allowJs": true,
    "checkJs": true,
    "allowImportingTsExtensions": true
  },
  "include": ["src/**/*.ts", "src/**/*.svelte"]
}
```

## `frontend/tsconfig.node.json`

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUnusedLocals": true,
    "noEmit": true,
    "allowImportingTsExtensions": true
  },
  "include": ["vite.config.ts"]
}
```

## `frontend/src/page_data/load.ts`

```typescript
/**
 * Load typed page data from the embedded JSON script tag.
 * The server renders page data as JSON inside <script id="pageData">.
 */
export function loadPageData<T>(): T {
  const script = document.querySelector<HTMLScriptElement>("#pageData");
  if (!script?.textContent) {
    throw new Error("No #pageData script tag found");
  }
  return JSON.parse(script.textContent) as T;
}
```

## `frontend/src/store.svelte.ts` (Global State)

```typescript
/**
 * Global reactive state using Svelte 5 $state rune.
 */
export const appState = $state({
  databaseName: "",
});

/**
 * Computed base paths derived from database name.
 */
export function basePath(): string {
  return appState.databaseName ? `/${appState.databaseName}/-/{name}` : "";
}

export function apiBasePath(): string {
  return appState.databaseName ? `/${appState.databaseName}/-/api/{name}` : "";
}
```

Alternative pattern using Svelte stores (used in datasette-libfec):

```typescript
import { writable, derived } from "svelte/store";

export const databaseName = writable<string>("");
export const basePath = derived(databaseName, ($db) =>
  $db ? `/${$db}/-/{name}` : ""
);
export const apiBasePath = derived(databaseName, ($db) =>
  $db ? `/${$db}/-/api/{name}` : ""
);
```

## Page Entry Point: `frontend/src/pages/{page}/index.ts`

```typescript
import { mount } from "svelte";
import PageComponent from "./{Page}Page.svelte";

const app = mount(PageComponent, {
  target: document.getElementById("app-root")!,
});

export default app;
```

## Page Component: `frontend/src/pages/{page}/{Page}Page.svelte`

```svelte
<script lang="ts">
  import type { IndexPageData } from "../../page_data/IndexPageData.types.ts";
  import { loadPageData } from "../../page_data/load.ts";
  import { appState } from "../../store.svelte.ts";
  import createClient from "openapi-fetch";
  import type { paths } from "../../../api.d.ts";

  const pageData = loadPageData<IndexPageData>();
  appState.databaseName = pageData.database_name;

  const client = createClient<paths>({ baseUrl: "/" });

  // Reactive state with Svelte 5 runes
  let items = $state<any[]>([]);
  let loading = $state(true);

  // Load data on mount
  async function loadItems() {
    loading = true;
    // Use typed API client
    const { data, error } = await client.GET(
      "/{database}/-/api/{name}/items",
      { params: { path: { database: pageData.database_name } } }
    );
    if (data) items = data.items;
    loading = false;
  }

  loadItems();
</script>

<h1>Page Title</h1>

{#if loading}
  <p>Loading...</p>
{:else}
  {#each items as item}
    <div>{item.title}</div>
  {/each}
{/if}
```

## Svelte 5 Runes Quick Reference

This stack uses **Svelte 5 with runes**, not Svelte 4 syntax:

```svelte
<script lang="ts">
  // Props (replaces export let)
  let { title, onSave }: { title: string; onSave: () => void } = $props();

  // Reactive state (replaces let with $:)
  let count = $state(0);
  let items = $state<string[]>([]);

  // Derived values (replaces $: computed)
  const doubled = $derived(count * 2);
  const total = $derived(items.reduce((sum, i) => sum + i.length, 0));

  // Side effects (replaces $: statements with side effects)
  $effect(() => {
    console.log("count changed:", count);
  });
</script>
```
