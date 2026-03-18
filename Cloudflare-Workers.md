# Cloudflare Workers

## Overview

StaticQL runs on Cloudflare Workers using `R2Repository` for R2 bucket storage or `FetchRepository` for CDN-based access. Both approaches work within the Workers runtime constraints.

---

## R2Repository Setup

```typescript
import { defineStaticQL } from "staticql";
import { R2Repository } from "staticql/repo/workers-r2";

export default {
  async fetch(request: Request, env: Env) {
    const config = JSON.parse(
      await env.BUCKET.get("staticql.config.json").then(o => o!.text())
    );

    const staticql = defineStaticQL(config)({
      repository: new R2Repository(env.BUCKET),
    });

    const { data } = await staticql
      .from("shrines")
      .where("slug", "eq", "some-shrine")
      .exec();

    return Response.json(data);
  },
};

interface Env {
  BUCKET: R2Bucket;
}
```

### R2Repository with prefix

If your data is stored under a prefix in the bucket, pass it as the second argument:

```typescript
new R2Repository(env.BUCKET, "staticql-data")
```

All reads and writes will be scoped to the `staticql-data/` prefix.

---

## FetchRepository on Workers

When data is served from a CDN rather than R2, use `FetchRepository`:

```typescript
import { FetchRepository } from "staticql/repo/fetch";

const staticql = defineStaticQL(config)({
  repository: new FetchRepository("https://cdn.example.com/"),
});
```

This issues `fetch()` calls to the CDN URL. On Workers, these requests benefit from Cloudflare's edge network.

---

## Caching on Workers

IndexedDB is **not available** in Cloudflare Workers. Use `InMemoryCacheProvider` for request-scoped caching:

```typescript
import { CachedRepository } from "staticql/repo/cached";
import { InMemoryCacheProvider } from "staticql";

const staticql = defineStaticQL(config)({
  repository: new CachedRepository(
    new R2Repository(env.BUCKET),
    new InMemoryCacheProvider()
  ),
});
```

Notes on caching strategies:

- `InMemoryCacheProvider` caches data for the lifetime of the request. Each new request starts with an empty cache.
- For persistent caching across requests, use Workers KV or the Cache API directly. StaticQL does not include built-in providers for these, but you can implement a custom `CacheProvider` interface.

---

## Wrangler Configuration

```jsonc
// wrangler.jsonc
{
  "name": "my-staticql-app",
  "main": "./dist/index.js",
  "compatibility_date": "2025-05-23",
  "compatibility_flags": ["nodejs_compat"],
  "r2_buckets": [
    { "binding": "BUCKET", "bucket_name": "my-staticql-data" }
  ]
}
```

The `nodejs_compat` flag is required for StaticQL's Node.js-compatible imports.

---

## Deploying Index Files to R2

```bash
# Generate indexes locally
npx staticql-gen-index staticql.config.json ./output

# Upload to R2
npx wrangler r2 object put my-staticql-data/index --file=./output/index --recursive
```

The exact upload command depends on your setup. You may use wrangler, the S3-compatible API, or a CI/CD pipeline to sync files to R2.
