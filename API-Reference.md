# API Reference

## QueryBuilder

Start a query by calling `staticql.from<T>(sourceName)`. All methods except `exec()`, `find()`, and `peek()` return `this` for chaining.

| Method | Signature | Description |
|--------|-----------|-------------|
| `from` | `from<T>(sourceName: string): QueryBuilder<T>` | Start a query for a source. Called on the `StaticQL` instance. |
| `where` | `.where(field, op, value)` | Add a filter condition. Operators: `"eq"`, `"startsWith"`, `"in"`. For `"in"`, pass `string[]`. |
| `join` | `.join(relationKey)` | Include a relation defined in the config. Can be called multiple times. |
| `orderBy` | `.orderBy(key, direction?)` | Sort results by an indexed field. Default: `"slug"`, `"asc"`. Direction: `"asc"` or `"desc"`. |
| `pageSize` | `.pageSize(n)` | Set records per page. Default: `20`. |
| `cursor` | `.cursor(value?, direction?)` | Set cursor for pagination. Pass `endCursor` from `pageInfo` for forward, `startCursor` for backward. Direction: `"after"` (default) or `"before"`. |
| `exec` | `.exec(): Promise<{ data: T[], pageInfo: PageInfo }>` | Execute the query and load full record data. |
| `find` | `.find(slug): Promise<T>` | Find a single record by slug. Joins are applied if configured. |
| `peek` | `.peek(): Promise<{ page: PrefixIndexLine[], pageInfo: PageInfo }>` | Return the index page without loading full data files. Useful for checking counts or cursors. |

### Example

```typescript
const result = await staticql
  .from<PostRecord>("posts")
  .where("category", "eq", "tech")
  .join("author")
  .orderBy("date", "desc")
  .pageSize(10)
  .exec();

// Next page
const page2 = await staticql
  .from<PostRecord>("posts")
  .where("category", "eq", "tech")
  .orderBy("date", "desc")
  .pageSize(10)
  .cursor(result.pageInfo.endCursor)
  .exec();
```

## PageInfo

Returned by `exec()` and `peek()` to support cursor-based pagination.

```typescript
interface PageInfo {
  hasNextPage: boolean;
  hasPreviousPage: boolean;
  startCursor?: string;
  endCursor?: string;
}
```

## Repositories

| Repository | Import | Environment | Description |
|-----------|--------|-------------|-------------|
| `FsRepository` | `staticql/repo/fs` | Node.js | Reads from the local filesystem |
| `FetchRepository` | `staticql/repo/fetch` | Browser, Workers | HTTP fetch from a CDN or URL |
| `R2Repository` | `staticql/repo/workers-r2` | Cloudflare Workers | Reads from Cloudflare R2 storage |
| `CachedRepository` | `staticql/repo/cached` | Any | Wraps another repository with a caching layer |

## CacheProviders

| Provider | Import | Environment |
|---------|--------|-------------|
| `InMemoryCacheProvider` | `staticql` (internal) | Any |
| `IndexedDBCacheProvider` | `staticql/cache/indexeddb` | Browser |

### IndexedDBCacheProvider Options

```typescript
new IndexedDBCacheProvider({
  version?: string,    // Build hash for cache invalidation
  dbName?: string,     // Default: "staticql-cache"
  storeName?: string,  // Default: "files"
})
```

When `version` differs from the stored version, the entire cache is cleared automatically.

## Utilities

### prefetch

Pre-fetches files in parallel to warm the cache.

```typescript
import { prefetch } from "staticql/prefetch";

await prefetch(repository, paths, concurrency?);
```

- `repository` -- A `StorageRepository` (typically `CachedRepository`).
- `paths` -- Array of relative file paths (from the manifest).
- `concurrency` -- Maximum parallel fetches. Default: `6`.

### staticQuery (SSG helper)

Executes a query and returns a JSON-serializable result with metadata. Designed for build-time usage in SSG/SSR frameworks.

```typescript
import { staticQuery } from "staticql/ssg";

const result = await staticQuery(staticql, (sq) =>
  sq.from<HerbsRecord>("herbs").exec()
);
// Returns { data, pageInfo, generatedAt }
```

`generatedAt` is an ISO 8601 timestamp of when the query was executed.

## CLI Tools

### Generate Indexes

```bash
npx staticql-gen-index <config> <outputDir> [options]
```

| Option | Description |
|--------|-------------|
| `--incremental` | Incremental update. Requires `--diff-file`. |
| `--diff-file=<path>` | Path to a JSON diff file for incremental mode. |
| `--no-gzip` | Skip `.gz` file generation. |
| `--manifest` | Generate `staticql-manifest.json` for prefetching. |

Example:

```bash
# Full rebuild with gzip and manifest
npx staticql-gen-index config.json output/ --manifest

# Incremental update
npx staticql-gen-index config.json output/ --incremental --diff-file=diff.json
```

### Generate Types

Generates TypeScript type definitions from the config schema.

```bash
npx staticql-gen-types <config> <outputDir>
```

Outputs `staticql-types.d.ts` in the specified directory.

## Diff Providers

For incremental index updates, use a diff provider to extract changed files, then pass the result to `--diff-file`.

| Provider | Import | Source |
|---------|--------|--------|
| `extractDiff` | `staticql/diff` | Core diff extraction function |
| Git CLI diff | `staticql/diff/cli` | Runs `git diff` locally |
| GitHub API diff | `staticql/diff/github` | Uses the GitHub API to get changed files |
| Filesystem diff | `staticql/diff/fs` | Compares filesystem state |
