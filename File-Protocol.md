# File Protocol (`file://`)

Use `ScriptRepository` when the page is opened straight from disk (`file://`): a local HTML file, a folder handed over as a zip, or any distribution without a web server.

| Repository | Works on a `file://` page? |
|------------|-----------------------------|
| `FsRepository` | No. It needs Node.js. |
| `FetchRepository` | No. Browsers block `fetch()` from a `file://` origin. |
| `ScriptRepository` | Yes. |

## How it works

`ScriptRepository` cannot use `fetch()`, so every file StaticQL needs is published as a tiny script, `<path>.js`, next to the page. When a query needs a file, the repository adds a `<script src="payload/<path>.js">` element. The script hands the file content back through `globalThis.__STATICQL_SCRIPT__.register(path, content)`.

- Only the files a query touches are loaded. Each file is loaded once and cached in memory.
- `staticql-gen-script` creates the `<path>.js` files from the output of `staticql-gen-index`, so the query code stays the same as with `FsRepository`.

## Quick start

### 1. Generate indexes and payloads

```bash
# 1. Build indexes (sources and index/ live in the same directory)
npx staticql-gen-index staticql.config.json data

# 2. Convert the sources and indexes into <path>.js payloads
npx staticql-gen-script staticql.config.json data dist/payload
```

### 2. Write the browser code

```typescript
// src/main.ts
import { defineStaticQL, type StaticQLConfig } from "staticql";
import { ScriptRepository } from "staticql/repo/script";
import config from "../staticql.config.json";

type Herb = { slug: string; name: string };

// Absolute URL of the payload folder, resolved from the page.
const repository = new ScriptRepository(new URL("./payload/", location.href).href);
const staticql = defineStaticQL(config as StaticQLConfig)({ repository });

async function main() {
  const { data } = await staticql
    .from<Herb>("herbs")
    .where("name", "eq", "ゴボウ")
    .exec();
  console.log(data);
}

main();
```

`baseUrl` must be an absolute URL (build it from `location.href` as above). A trailing slash is added if it is missing.

### 3. Bundle as a classic script

`<script type="module" src="...">` does not load from a `file://` page, because the page has an opaque origin. Bundle the browser code into a classic script (an IIFE) and load it with a plain `<script src>`. Any bundler works; this example uses esbuild.

```bash
npx esbuild src/main.ts --bundle --format=iife --platform=browser --target=es2020 --outfile=dist/app.js
```

```html
<!-- dist/index.html -->
<!doctype html>
<meta charset="utf-8">
<script src="./app.js"></script>
```

### 4. Open it

Open `dist/index.html` from disk. To share it, zip the whole `dist/` folder (`index.html`, `app.js`, `payload/`) and open `index.html` after extracting. Keep the relative layout, because the page finds `payload/` relative to itself.

## `staticql-gen-script`

```bash
npx staticql-gen-script <config> <dataDir> <outputDir> [--manifest]
```

| Argument / option | Description |
|-------------------|-------------|
| `<config>` | The same config JSON that `staticql-gen-index` reads. |
| `<dataDir>` | The directory that holds the sources and the generated `index/` (the output directory of `staticql-gen-index`). |
| `<outputDir>` | Where the `<path>.js` payloads are written. |
| `--manifest` | Also write `manifest.js`, a list of every payload path. Needed for [manifest mode](#choosing-how-absence-is-detected). |

What it converts:

- `.jsonl` files under `index/` (`.gz` files are skipped).
- Source files that match the `pattern` of a source in the config. Other files, including binary files, are not converted.
- Files must be valid UTF-8 text.

What it refuses to do (it exits with an error and writes nothing):

- `<outputDir>` exists and is not empty, or overlaps `<dataDir>` (the same directory, inside it, or containing it). A leftover payload would otherwise keep serving a file that was deleted.
- `<outputDir>` itself is a symbolic link.
- A symbolic link or a non-regular file is found among the files to convert.
- A file is not valid UTF-8, or there is nothing to convert.
- `--manifest` is used while a source file is named `manifest`, because its payload would collide with `manifest.js`.

If a failure happens while the payloads are being copied, the output directory is restored (removed if it was new, emptied if it already existed). This is a rollback on error, not an atomic publish; a killed process may leave partial output.

Run `staticql-gen-script` again after every `staticql-gen-index` run, into a fresh directory.

## Choosing how absence is detected

A `StorageRepository` must tell a file that does not exist from a file that cannot be read (see [[API Reference]]). A `<script>` element cannot: a missing file and an unreadable file both end in the same `error` event. `ScriptRepository` therefore offers two modes.

| | `lenient` (default) | `manifest` |
|--|---------------------|------------|
| Option | none | `{ absence: "manifest" }` and `staticql-gen-script --manifest` |
| A file that is not generated | Absent | Absent (decided from `manifest.js`, no request is made) |
| A generated file that cannot be read | **Treated as absent** | Error: `Existing manifest path failed to load: <path>` |
| Extra file to deploy | none | `manifest.js` |

```typescript
const repository = new ScriptRepository(
  new URL("./payload/", location.href).href,
  { absence: "manifest" },
);
```

```bash
npx staticql-gen-script staticql.config.json data dist/payload --manifest
```

### Caveat: `lenient` can hide missing results

In the default mode, every file that fails to load is treated as absent. If a file that **does** exist cannot be read, for example because of permissions, path length, URL encoding, or a file sync tool that has not finished copying, StaticQL does not raise an error. This is an exception, specific to `file://`, to the rule that only confirmed absence becomes `NotFoundError`.

What you see depends on which file is affected:

- An unreadable **index** file reads as "no entries", so a query can return fewer results, or none, without any error.
- An unreadable **source** file makes the query fail with `NotFoundError`.

Use `manifest` mode when silently incomplete results are not acceptable. Note that `manifest.js` lists every payload path, so it grows with the number of files (roughly 40 bytes per file in one measurement). Datasets with tens of thousands of files have not been tested. `manifest.js` must be deployed with the payloads.

Both modes treat a payload that loads but has a syntax or runtime error as an ordinary error, never as absence.

## Behavior and limits

- **Read only.** `writeFile`, `removeFile` and `removeDir` reject with "not supported". Generate indexes in Node.js with `FsRepository`.
- **Classic scripts only.** The page and your bundle must not rely on `type="module"` scripts.
- **Several repositories on one page.** Each payload is delivered to the `ScriptRepository` that requested it (through `document.currentScript`). A registration that cannot be matched to a request goes to the repository created last.
- **Browsers.** Tested in Chromium-based browsers. Firefox and Safari have not been tested; if you try them, please report the result in [Issue #41](https://github.com/migiwa-ya/staticql/issues/41).
- **Not converted.** Gzip files, binary files and files outside the source patterns are not available on a `file://` page.
- **Full scans load many files.** A query that reads every record, such as `exec()` without a `where`, loads almost every payload.
