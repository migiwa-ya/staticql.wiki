# Incremental Updates

## Overview

StaticQL supports incremental index updates to avoid rebuilding all indexes when only a few files change. This is significantly faster for large datasets where a full rebuild would be expensive.

Two approaches are available:

- **CLI-based** -- provide a diff file listing changed records.
- **Programmatic** -- use a diff provider to compute changes automatically.

---

## CLI Usage

```bash
# 1. Generate a diff file (list of changed records)
# Format: JSON array of DiffEntry objects (see below)

# 2. Run incremental update
npx staticql-gen-index config.json output/ --incremental --diff-file=changes.json
```

The diff file is a JSON array of `DiffEntry` objects:

```typescript
type DiffEntry = {
  status: "A" | "D" | "M";  // Added, Deleted, Modified
  source: string;             // Source name (e.g. "herbs")
  slug: string;               // Record slug
  fields?: Record<string, unknown>;  // Indexed field values
};
```

- `"A"` (Added) -- a new record. `fields` should contain the indexed field values.
- `"D"` (Deleted) -- a removed record. `fields` can be omitted.
- `"M"` (Modified) -- an updated record. `fields` should contain the new indexed field values.

---

## Programmatic Usage with extractDiff

Use `extractDiff` to compute the diff from version control and apply it directly:

```typescript
import { extractDiff } from "staticql/diff";
import { GitDiffProvider } from "staticql/diff/cli";

const diffEntries = await extractDiff({
  baseRef: "origin/main",
  headRef: "HEAD",
  baseDir: "./",
  config,
});

// Apply to indexer
const indexer = staticql.getIndexer();
await indexer.updateIndexesForFiles(diffEntries);
```

`extractDiff` reads the config to determine which files map to which sources, computes the diff between two refs, and returns a `DiffEntry[]` ready for the indexer.

---

## Diff Providers

| Provider | Import | Use Case |
|----------|--------|----------|
| `GitDiffProvider` | `staticql/diff/cli` | Local git repository. Runs `git diff` and `git show` to detect changes. |
| `GitHubDiffProvider` | `staticql/diff/github` | CI/CD pipelines. Uses the GitHub API to compare refs without a local checkout. |
| `FsDiffProvider` | `staticql/diff/fs` | Compares two directory snapshots. Useful when version control is not available. |

Pass a provider explicitly when the default (`GitDiffProvider`) is not appropriate:

```typescript
const diffEntries = await extractDiff({
  baseRef: "abc123",
  headRef: "def456",
  baseDir: "./",
  config,
  diffProvider: new GitHubDiffProvider({
    repo: "owner/repo",
    token: process.env.GITHUB_TOKEN,
  }),
});
```

---

## GitHub Actions Example

```yaml
- name: Incremental index update
  run: |
    node -e "
      const { extractDiff } = require('staticql/diff');
      const { GitHubDiffProvider } = require('staticql/diff/github');
      const config = require('./staticql.config.json');
      const fs = require('fs');

      extractDiff({
        baseRef: '${{ github.event.before }}',
        headRef: '${{ github.sha }}',
        baseDir: './',
        config,
        diffProvider: new GitHubDiffProvider({
          repo: '${{ github.repository }}',
          token: '${{ secrets.GITHUB_TOKEN }}',
        }),
      }).then(diff => {
        fs.writeFileSync('diff.json', JSON.stringify(diff));
      });
    "
    npx staticql-gen-index staticql.config.json ./ --incremental --diff-file=diff.json
```

This workflow computes the diff between the previous commit and the current one using the GitHub API, writes it to a file, then runs the CLI indexer in incremental mode. Only changed records are re-indexed.
