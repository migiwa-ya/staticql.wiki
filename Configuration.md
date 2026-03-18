# Configuration

All StaticQL configuration lives in a single `staticql.config.json` file at your project root.

## staticql.config.json

```json
{
  "sources": {
    "sourceName": {
      "type": "markdown",
      "pattern": "content/herbs/*.md",
      "schema": {
        "type": "object",
        "required": ["name"],
        "properties": {
          "name": { "type": "string" }
        }
      },
      "relations": {
        "tags": { "..." : "..." }
      },
      "index": {
        "name": {},
        "tagSlugs": { "indexDepth": 2 }
      },
      "customIndex": {
        "myField": { "indexDepth": 1 }
      }
    }
  }
}
```

Each key under `sources` defines a named data source. Every source requires `type` and `pattern`. The remaining fields (`schema`, `relations`, `index`, `customIndex`) are optional.

---

## Source Types

### `markdown`

Parses Markdown files. YAML frontmatter fields become record fields; the Markdown body is available as `raw`.

```json
{
  "type": "markdown",
  "pattern": "content/herbs/*.md"
}
```

### `yaml`

Parses YAML files. Each document (or array element) becomes a record.

```json
{
  "type": "yaml",
  "pattern": "content/tags.yaml"
}
```

### `json`

Parses JSON files.

```json
{
  "type": "json",
  "pattern": "content/data.json"
}
```

### Custom types

You can inject custom parsers (e.g. CSV, XML) at initialization time. See the [Parser Injection section in the README](https://github.com/migiwa-ya/staticql#parser-injection) for details.

---

## Index Configuration

StaticQL uses prefix-tree indexes for fast lookups. Two fields control indexing: `index` and `customIndex`.

### `index`

Defines indexes on fields that exist directly in the source records. A `slug` index is always created automatically; you do not need to declare it.

```json
"index": {
  "name": {},
  "tagSlugs": { "indexDepth": 2 }
}
```

Relation-derived indexes are also generated automatically. When a relation references a field (via `localKey` or `foreignKey`), an index for that field is created without manual configuration.

### `customIndex`

Defines indexes on computed or virtual fields that do not exist directly in the source data. The structure is identical to `index`.

```json
"customIndex": {
  "normalizedName": { "indexDepth": 1 }
}
```

### `indexDepth`

Controls how many characters of the field value are used for directory partitioning in the prefix tree.

| Value | Effect |
|-------|--------|
| 1 (default) | Fewer index files, each containing more entries |
| 2-10 | More index files, each containing fewer entries |

- **Default: 1.** Suitable for most use cases.
- Increase the depth when a single prefix bucket becomes large (thousands of entries sharing the same first character). This reduces per-file size and speeds up lookups.
- Decrease is not possible below 1.
- Valid range: 1 through 10.

See [[Performance]] for tuning guidance on when to increase index depth.

---

## Relations

StaticQL supports six relation types, split into two categories: direct and through.

### Direct Relations

Direct relations link two sources using a key on one side and a matching key on the other.

#### `hasOne`

One record in the source maps to exactly one record in the target.

```json
"recipeGroup": {
  "to": "recipeGroups",
  "localKey": "recipeGroupSlug",
  "foreignKey": "slug",
  "type": "hasOne"
}
```

#### `hasMany`

One record in the source maps to multiple records in the target.

```json
"tags": {
  "to": "tags",
  "localKey": "tagSlugs",
  "foreignKey": "slug",
  "type": "hasMany"
}
```

#### `belongsTo`

Inverse of `hasOne` or `hasMany`. The foreign key lives on the current source.

```json
"herb": {
  "to": "herbs",
  "localKey": "herbSlug",
  "foreignKey": "slug",
  "type": "belongsTo"
}
```

#### `belongsToMany`

Inverse with multiple matches. The foreign key on the current source matches multiple records in the target.

```json
"herbs": {
  "to": "herbs",
  "localKey": "herbSlugs",
  "foreignKey": "slug",
  "type": "belongsToMany"
}
```

### Through Relations

Through relations traverse an intermediate source to reach the target.

#### `hasOneThrough`

Resolves a single target record by passing through an intermediate source.

```json
"process": {
  "to": "processes",
  "through": "recipeGroups",
  "sourceLocalKey": "recipeGroupSlug",
  "throughForeignKey": "slug",
  "throughLocalKey": "processSlug",
  "targetForeignKey": "slug",
  "type": "hasOneThrough"
}
```

Resolution path: source record -> `sourceLocalKey` matches intermediate's `throughForeignKey` -> intermediate's `throughLocalKey` matches target's `targetForeignKey` -> one target record.

#### `hasManyThrough`

Resolves multiple target records by passing through an intermediate source.

```json
"recipes": {
  "to": "recipes",
  "through": "recipeGroups",
  "sourceLocalKey": "slug",
  "throughForeignKey": "combinedHerbs.slug",
  "throughLocalKey": "slug",
  "targetForeignKey": "recipeGroupSlug",
  "type": "hasManyThrough"
}
```

Resolution path: source record -> `sourceLocalKey` matches intermediate's `throughForeignKey` -> intermediate's `throughLocalKey` matches target's `targetForeignKey` -> multiple target records.

### Through relation fields

| Field | Description |
|-------|-------------|
| `to` | Target source name |
| `through` | Intermediate source name |
| `sourceLocalKey` | Field on the source record |
| `throughForeignKey` | Field on the intermediate that matches `sourceLocalKey` |
| `throughLocalKey` | Field on the intermediate that links to the target |
| `targetForeignKey` | Field on the target that matches `throughLocalKey` |

Dot notation is supported for nested fields (e.g. `combinedHerbs.slug`).

---

## Schema (JSON Schema)

The `schema` field accepts a JSON Schema (draft-7 subset) for validating records at index-generation time. Records that fail validation produce warnings.

```json
"schema": {
  "type": "object",
  "required": ["slug", "name"],
  "properties": {
    "slug": { "type": "string" },
    "name": { "type": "string" },
    "tagSlugs": {
      "type": "array",
      "items": { "type": "string" }
    }
  }
}
```

Supported keywords include `type`, `properties`, `required`, `items`, `enum`, and nested `object`/`array` types. The schema is also used by `staticql-gen-types` to generate TypeScript type definitions.
