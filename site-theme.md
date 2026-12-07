# Site Theme Specification (`site-theme/0.1`)

A `sitetheme` directory decouples content models, custom block contracts, and page starter templates from both stored documents (`content/`) and any specific site frontend (Nuxt, Astro, static exporters, etc.).

## Directory Layout

```text
my-site-theme/
  content-types/
    post.json
    caseStudy.json
    page.json
  blocks/
    testimonial.json
  templates/
    home.json
    about.json
```

All folders live visibly at the root of the site-theme package/directory so both authors and agents can inspect and edit them alongside content.

## Shared Field Vocabulary

Both `content-types/*.json` metadata schemas, `blocks/*.json` contracts, and canvas `repeater` blocks use the same field types:

| Type | Stored value | Notes |
| --- | --- | --- |
| `text` | `string` | Single-line plain text input (`Name`, `Role`, `Label`). Multi-line or formatted prose uses child `paragraph` blocks instead. |
| `link` | `{ "url": string, "docId"?: string, "label"?: string }` | Unified external URL + internal document link (resolves slug renames via `docId`). |
| `image` | `string` (asset ID in `doc.assets`) | Image upload or URL mapped to `assets`. |
| `file` | `string` (asset ID in `doc.assets`) | Downloadable file asset reference. |
| `select` | `string` | Constrained to declared `options: string[]` (`label` + `value` optional). |
| `boolean` | `boolean` | Checkbox / switch. |
| `number` | `number` | Numeric field. |
| `date` | `string` | ISO date (`YYYY-MM-DD`). |

## Custom Block Contracts (`blocks/<name>.json`)

Custom blocks store cleanly in `content-graph/0.1` as `"type": "group"` (with `"contract": "<name>"`) so any core tool or validator handles them portably, while theme-aware editors and frontends load `blocks/<name>.json`:

```json
{
  "schema": "site-theme/0.1",
  "type": "block",
  "name": "testimonial",
  "label": "Testimonial",
  "hint": "Quote with person, role, and organization",
  "fields": [
    { "key": "name", "label": "Name", "type": "text" },
    { "key": "role", "label": "Role", "type": "text" },
    { "key": "organization", "label": "Organization", "type": "text" },
    { "key": "link", "label": "Link", "type": "link" }
  ],
  "children": ["paragraph"]
}
```

## Repeater Blocks (`type: "repeater"`)

A `repeater` stores its field definitions directly on the node alongside its `items`, plus a `view` (`"list"`, `"grid"`, `"specs"`, or `"tabs"`) so card grids, key–value specs, and lists share one structure cleanly:

```json
{
  "id": "repeater-specs",
  "type": "repeater",
  "view": "specs",
  "fields": [
    { "key": "label", "label": "Spec", "type": "text" },
    { "key": "value", "label": "Value", "type": "text" },
    { "key": "link", "label": "Link", "type": "link" }
  ],
  "items": [
    { "label": "Client", "value": "USCIS", "link": { "url": "https://uscis.gov" } }
  ]
}
```

## Collection Blocks (`type: "collection"`)

A `collection` declares a dynamic query resolved by renderers at build or request time:

```json
{
  "id": "collection-latest-writing",
  "type": "collection",
  "kind": "post",
  "limit": 4,
  "sort": "date_desc",
  "view": "list"
}
```

## Page & Content Templates (`templates/<name>.json`)

Templates define `id`, `label`, `kind`, `doc` metadata defaults (automatically setting `doc.template = "<name>"`), and starter `nodes`/`children` stamped into newly created pages:

```json
{
  "schema": "site-theme/0.1",
  "id": "home",
  "label": "Home Page",
  "kind": "page",
  "doc": {
    "uri": "/",
    "displayHeading": "Bottom Line Up Front"
  },
  "children": ["collection-work", "collection-writing"],
  "nodes": {
    "collection-work": { "id": "collection-work", "type": "collection", "kind": "caseStudy", "limit": 6, "view": "grid" },
    "collection-writing": { "id": "collection-writing", "type": "collection", "kind": "post", "limit": 4, "view": "list" }
  }
}
```

## Content Types (`content-types/<kind>.json`)

Content-type manifests define document kinds (`post`, `caseStudy`, `page`, etc.) and any structured metadata fields shown in the editor’s **Content** inspector tab.
