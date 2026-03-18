# Performance

## How Queries Work

Every query follows a multi-step fetch flow. When using `FetchRepository`, each step translates to one or more HTTP requests.

1. **Prefix tree traversal** -- The query reads `_prefixes.jsonl` at the index root, then recurses into matching subdirectories based on the filter value.
2. **Index file reading** -- Once the correct leaf directory is reached, `_index.jsonl` is read to obtain matching slugs and their indexed field values.
3. **Data file loading** -- Individual data files (Markdown, YAML, JSON, etc.) are loaded by slug.
4. **Join resolution** -- For each joined relation, steps 1-3 are repeated against the related source.

Minimizing the number of these round-trips is the primary lever for improving query performance.

## IndexDepth Tuning

`indexDepth` controls how many characters of the indexed value are used to build the prefix tree directory structure.

- **Higher depth** = deeper tree = more HTTP requests to traverse, but each index file is smaller.
- **Lower depth** = shallower tree = fewer HTTP requests, but each index file is larger.

### Recommendations

| Data Scale | Records | Recommended IndexDepth | Notes |
|-----------|---------|----------------------|-------|
| Small | ~100 | 1 | Few files, fast even without caching |
| Medium | ~1,000 | 1 | Combine with gzip |
| Large | ~6,000+ | 1 | Combine with gzip + client cache |

For most use cases, `indexDepth: 1` strikes the best balance. Deeper trees increase latency due to sequential HTTP round-trips during prefix traversal. Instead of increasing depth, apply gzip and client-side caching to handle larger datasets.

## Client Cache (CachedRepository)

`CachedRepository` wraps any `StorageRepository` and caches the results of `readFile`, `openFileStream`, `exists`, and `listFiles`. Subsequent calls for the same path return instantly from cache.

```typescript
import { FetchRepository } from "staticql/repo/fetch";
import { CachedRepository } from "staticql/repo/cached";
import { IndexedDBCacheProvider } from "staticql/cache/indexeddb";

const repo = new CachedRepository(
  new FetchRepository("https://cdn.example.com/"),
  new IndexedDBCacheProvider({ version: "build-abc123" })
);
```

Key points:

- **IndexedDBCacheProvider** stores cached data in the browser's IndexedDB. Data persists across page reloads and sessions.
- **Version string** triggers a full cache clear when it changes. Pass your build hash so that deployments automatically invalidate stale caches.
- **InMemoryCacheProvider** is available for non-browser environments (Cloudflare Workers, Node.js) where IndexedDB is not available. It caches in memory for the lifetime of the process or request.

### Client-side initialization pattern

In a typical setup, the client needs to fetch the config and create a StaticQL instance. Wrap this in a singleton so it's only done once:

```typescript
// src/lib/staticql-client.ts
import { defineStaticQL, type StaticQLConfig } from "staticql";
import { FetchRepository } from "staticql/repo/fetch";
import { CachedRepository } from "staticql/repo/cached";
import { IndexedDBCacheProvider } from "staticql/cache/indexeddb";

let instance: ReturnType<ReturnType<typeof defineStaticQL>> | null = null;

export async function getStaticQL() {
  if (instance) return instance;

  const config: StaticQLConfig = await fetch("/staticql.config.json").then(
    (r) => r.json()
  );

  instance = defineStaticQL(config)({
    repository: new CachedRepository(
      new FetchRepository("/"),
      new IndexedDBCacheProvider({ version: __STATICQL_VERSION__ })
    ),
  });

  return instance;
}

declare const __STATICQL_VERSION__: string;
```

Inject `__STATICQL_VERSION__` at build time via your bundler. For example, in Astro/Vite:

```typescript
// astro.config.ts
export default defineConfig({
  vite: {
    define: {
      __STATICQL_VERSION__: JSON.stringify(Date.now().toString(36)),
    },
  },
});
```

Then use it in components:

```typescript
const staticql = await getStaticQL();
const { data } = await staticql
  .from<HerbsRecord>("herbs")
  .orderBy("name")
  .pageSize(10)
  .exec();
```

## gzip

The `staticql-gen-index` CLI generates `.gz` files alongside all `.jsonl` index files by default. To disable this, pass `--no-gzip`.

```bash
# Default: generates .jsonl + .jsonl.gz
npx staticql-gen-index config.json output/

# Skip gzip generation
npx staticql-gen-index config.json output/ --no-gzip
```

For this to take effect, your CDN or server must serve the `.gz` variant when the client sends `Accept-Encoding: gzip`. Most CDNs handle this automatically:

- **Cloudflare** -- Serves pre-compressed files or compresses on the fly.
- **Vercel / Netlify** -- Automatic gzip/brotli for static assets.
- **GitHub Pages** -- Compresses responses automatically (pre-compressed `.gz` files are not used directly).

## CDN Caching

StaticQL does not control HTTP cache headers -- that is server-side configuration. Recommended `Cache-Control` values:

| File Type | Cache-Control | Reason |
|-----------|--------------|--------|
| Index files (`.jsonl`) | `public, max-age=86400, s-maxage=604800` | Rebuilt on each deploy |
| Data files (`.md`, `.yaml`) | `public, max-age=86400, s-maxage=604800` | Same |

Notes:

- GitHub Pages defaults to `max-age=600`, which is sufficient for development but short for production traffic.
- Cloudflare, Vercel, and Netlify apply their own caching layers and may override or extend these headers.
- Combining CDN caching with `CachedRepository` (client-side) gives two layers of cache, reducing both latency and origin load.

## Prefetching

Prefetching loads all index files in parallel to warm the client cache before any queries run. This is most effective when combined with `CachedRepository`.

### Generate the manifest

```bash
npx staticql-gen-index config.json output/ --manifest
```

This creates `staticql-manifest.json` in the output directory, listing all index file paths.

### Use in code

```typescript
import { prefetch } from "staticql/prefetch";

const manifest = await fetch("/staticql-manifest.json").then(r => r.json());
await prefetch(repository, manifest);
```

`prefetch` fetches up to 6 files concurrently by default. You can pass a third argument to adjust concurrency:

```typescript
await prefetch(repository, manifest, 10);
```

After prefetching completes, all subsequent queries that hit the cached index files will resolve without additional HTTP requests.
