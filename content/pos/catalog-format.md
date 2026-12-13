---
title: Catalog import, export, and sync
linkTitle: Catalog import & format
description: Import, export, and sync items, choice items, departments, pricing, and layered quick menus using the ohretail.catalog v1 format.
weight: 25
status: pilot
---

Oh! Retail POS uses one open JSON format — `ohretail.catalog` v1 — for bulk
catalog imports, catalog exports, AI-assisted catalog building, and syncing
items between linked stores.

{{< callout note >}}
Catalog import, export, and store sync run on your store's main Oh! Retail site,
not on an [installed register](local-register/_index.md). Changes you apply
reach every installed register on its next sync.
{{< /callout >}}

## Import a catalog file

Every import previews first so you can review every change before anything is
saved.

1. Open **Back Office → Catalog import & export**.
2. Choose **Catalog file (.json or .ndjson)** to upload a file (up to 16 MB),
   or paste the content directly into **Or paste JSON / NDJSON**.
3. Under **Existing records**, choose **Update existing records** or **Add
   missing records only (skip existing)**.
4. Under **Scopes to accept**, check each part of the file you want to apply.
   At least one scope must be checked.
5. Choose **Preview import**. Oh! Retail checks the file against your live
   catalog and lists what will be created, updated, skipped, or flagged without
   saving anything.
6. Review any warnings or errors, then choose **Apply import**.

If you pick a different file or change any option after previewing, run
**Preview import** again before applying. If your catalog changes between
preview and apply, Oh! Retail refuses the save and asks you to preview again.

{{< callout warning >}}
**Include stock quantities** writes directly to stock history and can't be
undone. **Allow moving barcodes on open receiving invoices** reassigns barcodes
that appear on draft receiving invoices. Both stay off by default and ask you
to confirm before saving.
{{< /callout >}}

## Build and stage items with AI

You can work with an AI assistant in two ways — either by downloading a starter
pack for any chat app, or by connecting an MCP-compatible assistant directly so
it can read your store data and load items straight into a confirmation screen.

### Option 1: Use any chat AI (no setup)

Three buttons at the top of **Back Office → Catalog import & export** give any
chat assistant everything it needs to generate a valid file for your store:

- **Download AI starter pack** (`/api/catalog/v1/starter-pack?download=1`) —
  one JSON file combining your store's departments, categories, product groups,
  bottle deposits, vendors, up to 20 sample items, authoring rules, and schema
  link.
- **Open store context JSON** (`/api/catalog/v1/context`) — just your store's
  live departments, categories, product groups, bottle-deposit items, vendors,
  quick menus (and grid column count), and deposit policy.
- **Open JSON Schema** (`/api/catalog/v1/schema`, also downloadable here as
  [ohretail.catalog.v1.schema.json](/schemas/ohretail.catalog.v1.schema.json)) —
  the strict JSON Schema (Draft 2020-12) for the format.

{{< callout type="tip" title="Quick chat workflow" >}}
1. Choose **Download AI starter pack**.
2. Upload it to your AI chat alongside your vendor price list, invoice PDF, or
   product notes, and ask for an `ohretail.catalog` v1 JSON document in
   `"mode": "upsert"`.
3. Paste the result into **Or paste JSON / NDJSON** (or upload it as a `.json`
   file) and choose **Preview import**.
4. Review the preview, then choose **Apply import**.
{{< /callout >}}

### Option 2: Connect an AI assistant directly (MCP & staged drafts)

MCP clients that support custom Bearer headers (such as Claude Code, Codex, and
Cursor) and custom HTTP scripts can connect directly to your store to inspect
existing items, self-check their output, and stage a draft for your review.

{{< callout note >}}
**Assistants can never apply changes to your live catalog.** Scoped **Read &
Stage** tokens only allow reading store data, running dry-run validation, and
staging pending drafts. Stock quantities and open-receiving barcode moves are
never pre-enabled on drafts. Changes only take effect when a signed-in employee
reviews the live diff in a browser and chooses **Apply draft**.
{{< /callout >}}

#### 1. Create a Read & Stage token (administrator only)

1. Open **Back Office → Catalog import & export** and scroll to **AI assistant
   access (MCP & API)**.
2. Enter a **New token name** (for example `Claude Code`) and choose **Expires
   in days** (`0` for no expiration, up to `365`).
3. Choose **Create Read & Stage token**.
4. Copy the token (`pos_ai_…`) right away — Oh! Retail stores only a hash and
   never shows the token again.

Add the printed snippet to your MCP client configuration (you can use either
`/api/catalog/v1/mcp` or `/mcp`):

```json
{
  "mcpServers": {
    "ohretail-catalog": {
      "type": "http",
      "url": "https://<your-store>/api/catalog/v1/mcp",
      "headers": {
        "Authorization": "Bearer pos_ai_<your-token>"
      }
    }
  }
}
```

#### 2. Let the assistant read, validate, and stage a draft

Once connected, the assistant has four read-and-stage tools:

| MCP tool | What it does |
| --- | --- |
| `catalog_context` | Reads your store's live departments, categories, product groups, deposit items, vendors, quick menus, and deposit rules. |
| `catalog_search` | Searches existing items and choices by name, ID, vendor, department, or barcode (including UPC-E/UPC-A variants) so the assistant matches your store's naming and avoids duplicates. |
| `catalog_validate` | Runs a dry-run validation against your live catalog so the assistant can fix typos or barcode conflicts before bothering you. |
| `catalog_stage_import` | Validates and saves a pending draft (up to 1 MB, expires in 72 hours, up to 20 pending drafts per store) and returns a direct review link. |

#### 3. Review and confirm the draft

1. Open the review link the assistant gives you — or open **Back Office →
   Catalog import & export**, find the draft under **Pending drafts waiting for
   review**, and choose **Review draft**.
2. Inspect the live summary (`Create`, `Update`, `Unchanged`, warnings) and the
   **Effective changes in this draft** table showing **Before → After** price,
   name, barcode, tagalong, choice-option, and quick-menu changes (including any
   choices being converted into quick menus). Choose **Download raw payload** if
   you want to inspect the full JSON.
3. Adjust **Existing records**, **Scopes to accept**, or **Additional options**
   if needed, then choose **Re-preview with options**.
4. Choose **Apply draft** to save everything atomically — or **Discard draft**
   to throw it away without touching your catalog.

If your catalog changes while you are reviewing a draft, Oh! Retail refuses the
save, refreshes the preview, and asks you to review the updated diff before
applying. Both applying and discarding immediately clear the stored payload.

To cut off an assistant at any time, choose **Revoke** beside its token under
**AI assistant access (MCP & API)**. Revoking a token immediately blocks future
requests and discards any pending drafts that token staged.

## Export your catalog

On **Back Office → Catalog import & export**, under **Export catalog**:

1. Choose **File format**: **NDJSON stream (.ndjson)** for full catalogs and
   syncing, or **JSON document (.json)** for smaller edits and AI tools.
2. Choose **Export mode**: **Snapshot** (authoritative within the scopes you
   select) or **Upsert** (patch-friendly; omits empty defaults).
3. Optionally enter comma-separated department IDs in **Filter departments**.
4. Choose **Scopes to include** and any **Additional options**.
5. Choose **Download catalog**.

When exporting for another store that has different bottle-deposit laws, check
**Exclude bottle-deposit tagalongs and group deposits**.

## Format specification (`ohretail.catalog` v1)

Files are UTF-8 encoded in either of two shapes:

- **JSON (`.json`)** — one JSON object with header fields and a `records` array.
  Best for AI generation, small batches, and lookup responses.
- **NDJSON (`.ndjson`)** — one JSON object per line. Line 1 is a header object
  with `"kind": "header"`, followed by one record object per line. Best for
  full-catalog exports and store-to-store sync.

### Complete JSON example

```json
{
  "format": "ohretail.catalog",
  "version": 1,
  "mode": "upsert",
  "scopes": ["core", "pricing", "barcodes", "choices", "tagalongs", "departments", "product_groups"],
  "records": [
    {
      "kind": "department",
      "id": "drinks",
      "name": "Cold Drinks",
      "target_margin_bp": 3500
    },
    {
      "kind": "department",
      "id": "BotDep",
      "name": "Bottle Deposits",
      "role": "bottle_deposit"
    },
    {
      "kind": "item",
      "id": "BOTDEP-10",
      "name": "Bottle Deposit 10c",
      "dept": "BotDep",
      "price": 0.10
    },
    {
      "kind": "product_group",
      "id": "pg-soda-cans",
      "name": "12oz Soda Cans",
      "unit_price": 1.49,
      "mix_match": true,
      "volume": [
        { "quantity": 3, "unit_price": 1.25 }
      ],
      "bottle_deposit": { "item_id": "BOTDEP-10", "mode": "per_size" }
    },
    {
      "kind": "item",
      "id": "049000006346",
      "name": "Cola 12oz Can",
      "dept": "drinks",
      "price": 1.49,
      "cost": 0.62,
      "vendor": "Valley Beverage",
      "product_group": "pg-soda-cans",
      "payment": { "snap": true, "ebt_cash": true }
    },
    {
      "kind": "item",
      "id": "049000006346-6PK",
      "name": "Cola 12oz 6-Pack",
      "dept": "drinks",
      "price": 6.99,
      "cost": 3.50,
      "skus": [
        { "code": "049000028904", "qty": 1 }
      ],
      "tagalongs": [
        { "item_id": "BOTDEP-10", "qty": 6 }
      ]
    },
    {
      "kind": "choice",
      "id": "choice:cola-12oz",
      "name": "Cola 12oz",
      "dept": "drinks",
      "skus": [
        { "code": "04963406", "qty": 1 }
      ],
      "options": [
        { "item_id": "049000006346", "qty": 1 },
        { "item_id": "049000006346-6PK", "qty": 1 }
      ]
    }
  ]
}
```

### NDJSON equivalent

In `.ndjson`, line 1 replaces the outer wrapper with `"kind": "header"`, and
every following line is one record:

```json
{"kind":"header","format":"ohretail.catalog","version":1,"mode":"snapshot","coverage":{"all":true},"source":{"id":"store-north"},"scopes":["core","pricing","barcodes"]}
{"kind":"item","id":"049000006346","name":"Cola 12oz Can","dept":"drinks","price":1.49,"cost":0.62}
```

### Header fields

| Field | Required | Meaning |
| --- | --- | --- |
| `format` | Yes | Must be `"ohretail.catalog"`. |
| `version` | Yes | Must be `1`. |
| `mode` | Yes | `"upsert"` or `"snapshot"`. |
| `scopes` | No | List of scopes carried in the file. Defaults to all nine scopes if omitted. |
| `coverage` | Snapshot | Declares what a snapshot covers: `{"all": true}` or `{"departments": ["drinks"]}`. |
| `pricing_role` | No | `"authoritative"` (default) or `"suggested"`. Under `"suggested"`, existing store prices and costs are not overwritten and new items receive a `suggested_price` for review. |
| `source` | Snapshot | Provenance metadata (`id` is required in `snapshot` mode): `{"id": "store-north", "name": "North Store", "exported_at": "2026-12-12T18:00:00Z"}`. |
| `matches` | Lookup | Returned by unknown-barcode lookups, mapping each queried barcode to `{ "id", "matched_via", "qty" }` or `null`. |

### Write modes: `upsert` vs. `snapshot`

**`upsert`**
: Partial updates and additions. Any field you omit stays untouched on existing
  records. Pass `null` to clear a nullable field (such as `product_group`,
  `payment`, or `target_margin_bp`). On `skus`, pass `"skus_mode": "merge"` to
  add barcodes without replacing existing ones, and use `remove_skus` to delete
  specific alternate barcodes.

**`snapshot`**
: Authoritative state for the active scopes and `coverage`. Omitted optional
  fields within active scopes converge to empty/default values (for example,
  omitting `tagalongs` clears non-deposit tagalongs when the `tagalongs` scope
  is active). Records missing from a snapshot are never deleted automatically.

### Scopes

| Scope | What it controls |
| --- | --- |
| `core` | Item `name`, `dept`, `vendor`, `vendor_number`, `dib_id`, `prompt_price`, `prompt_quantity`, `payment` (`snap`, `ebt_cash`, `fleet`). |
| `pricing` | Item `price`, `cost`, `target_margin_bp`; product-group `unit_price`, `mix_match`, `volume`, `bundle_quantity`, `bundle_price`; department `target_margin_bp` and `discount`. |
| `barcodes` | Alternate barcodes in `skus` (`code`, `qty`) and `remove_skus`. |
| `choices` | `choice` records, their `name`, `options`, and choice `prompt_price`/`prompt_quantity`. |
| `tagalongs` | Item and choice `tagalongs`, and product-group `bottle_deposit`. |
| `vendors` | Multi-vendor ordering rows in `vendors` (`vendor`, `vendor_number`, `units_per_case`, `case_cost`). |
| `departments` | `category` records and `department` `name`, `category`, `role`, `deposit_review`. |
| `product_groups` | `product_group` records and item/choice `product_group` membership. |
| `quick_menus` | `quick_menu` records for layered touchscreen menus and converting choices into menus (import, export, and staged drafts; not included in store-to-store peer sync). |

Store-local fields (`location`, `scale_barcode_code`, `label_barcode`) and
`stock` are never included in scopes and are ignored unless explicitly turned
on during import.

### Record kinds

Records can appear in any order, though putting categories, departments, product
groups, leaf items, and then choice items makes files easier to read.

#### `category`

| Field | Type | Notes |
| --- | --- | --- |
| `kind` | `"category"` | Required. |
| `id` | string (1–64) | Required. |
| `name` | string (1–100) | Required. |

#### `department`

| Field | Type | Notes |
| --- | --- | --- |
| `kind` | `"department"` | Required. |
| `id` | string | Required; matches the item `dept` code. |
| `name` | string | Display name shown on the register menu. |
| `category` | string or `null` | References a `category` `id`. |
| `role` | `""` or `"bottle_deposit"` | Marks a department as a bottle-deposit department. |
| `target_margin_bp` | integer (0–9999) or `null` | Basis points (`3500` = 35%). |
| `deposit_review` | boolean | Flags items in this department for deposit review. |
| `discount` | object or `null` | `{ "per_item": bool, "tiers": [{ "quantity", "kind": "percent" \| "amount", "percent_bp" \| "amount" }], "excluded_item_ids": [...] }`. |

#### `product_group`

| Field | Type | Notes |
| --- | --- | --- |
| `kind` | `"product_group"` | Required. |
| `id` | string (1–128) | Required. |
| `name` | string (1–100) | Required. |
| `unit_price` | number (≥ 0) | Set `0` to keep each item's own price while sharing group deals. |
| `mix_match` | boolean | Whether items in the group combine toward volume/bundle tiers. |
| `volume` | array (max 20) | `[{ "quantity": 3, "unit_price": 1.25 }]`. Each tier's `unit_price` must stay at or below the group's `unit_price` when set. |
| `bundle_quantity` | integer (≥ 0) | Bundle size (for example `2` for "2 for $3.00"). |
| `bundle_price` | number (≥ 0) | Total price for `bundle_quantity` units. |
| `bottle_deposit` | object or `null` | `{ "item_id": "BOTDEP-10", "mode": "per_size" \| "per_unit" }`. |

#### `item`

| Field | Type | Notes |
| --- | --- | --- |
| `kind` | `"item"` | Required. |
| `id` | item ID | Required. 1–64 chars, no whitespace or `/ ? # % \`, and not `new`. |
| `name` | string | Required when creating a new item. |
| `dept` | string | Department ID (`""` for Unassigned). |
| `price` | number | Dollars, up to 2 decimal places. Negative values are allowed for deposit credits. |
| `cost` | number (≥ 0) | Dollars, up to 4 decimal places. |
| `suggested_price` | number (≥ 0) or `null` | Advisory price used when `pricing_role` is `"suggested"`. |
| `vendor`, `vendor_number`, `dib_id` | string | Primary vendor fields. |
| `prompt_price`, `prompt_quantity` | boolean | Cashier prompts at the register. |
| `target_margin_bp` | integer (0–9999) or `null` | Item-level target margin in basis points. |
| `product_group` | string or `null` | References a `product_group` `id`. |
| `skus` | array | Alternate barcodes: `[{ "code": "049000028904", "qty": 1 }]`. `qty` defaults to `1` (use `24` for a 24-pack case barcode). |
| `skus_mode` | `"replace"` or `"merge"` | Controls whether `skus` replaces or appends to existing alternate barcodes. |
| `remove_skus` | array of strings | Specific alternate barcodes to remove in `upsert` mode. |
| `tagalongs` | array (max 200) | `[{ "item_id": "BOTDEP-10", "qty": 6 }]`. Targets must be ordinary items without price/quantity prompts. |
| `vendors` | array | Multi-vendor ordering rows: `[{ "vendor", "vendor_number", "units_per_case", "case_cost" }]`. |
| `payment` | object or `null` | `{ "snap": bool, "ebt_cash": bool, "fleet": { "category": "nonfuel" \| "fuel", "product_code": "...", "unit": "each" \| "gallon" \| "liter" \| "hour" } \| null }`. |
| `location` | string | Local-only (requires **Include local fields**). |
| `scale_barcode_code` | 5 digits or `null` | Local-only; price-embedded scale product code. |
| `label_barcode` | string or `null` | Local-only; barcode printed on shelf labels. |
| `stock` | number | Stock-only (requires **Include stock quantities**). |

#### `choice`

A **choice** record represents a barcode or button that opens a picker on the
register (see [One barcode, several choices](items.md#one-barcode-several-choices)).

| Field | Type | Notes |
| --- | --- | --- |
| `kind` | `"choice"` | Required. |
| `id` | item ID | Required. |
| `name` | string | Required when creating a new choice. |
| `dept` | string | Department ID. |
| `options` | array (1–200) | Required when creating a choice: `[{ "item_id": "049000006346", "qty": 1 }]`. Can point to items or nested choices (no cycles). |
| `skus`, `skus_mode`, `remove_skus` | array / string | Barcodes that open this choice at the register. |
| `prompt_price`, `prompt_quantity` | boolean | Prompts shown when selecting this choice. |
| `product_group`, `tagalongs`, `scale_barcode_code` | same as `item` | Optional choice-level attachments and scale code. |

#### `quick_menu`

A **`quick_menu`** record builds or updates a layered touchscreen menu on the
register (see [Arrange the register menu](quick-menu.md)) — for example
**Feed → Chicken Feed → Layer Pellets 50#**. Use `quick_menu` for touchscreen
navigation and keep `choice` for barcodes that open a picker when scanned.

```json
{
  "kind": "quick_menu",
  "id": "menu:feed",
  "name": "Feed",
  "background": "#1f4d2e",
  "foreground": "#ffffff",
  "tiles": [
    { "menu": "menu:chicken" },
    { "menu": "menu:horse" },
    { "action": "account_payment" }
  ]
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `kind` | `"quick_menu"` | Required. |
| `id` | string (1–200) | Required. Matches an existing catalog department ID or custom menu ID, or creates a new custom menu with a stable internal ID (plain menu IDs never collide with item barcodes). |
| `name` | string (1–100) | Required when creating a custom menu (unless omitted on `replaces_choice`, which inherits the choice's current name). Must be unique across custom menus. |
| `hidden` | boolean | Whether the menu is hidden from the register's left sidebar. New custom menus linked from another menu default to `true` (clean submenu); top-level custom menus default to `false`. |
| `background`, `foreground` | `#RRGGBB` or `""` | Optional tile/tab colors. Empty string follows the register theme. |
| `tiles` | array (max 100,000) | Ordered tiles. Each tile sets **exactly one** of `"item"` (item or choice ID), `"menu"` (target quick menu ID), or `"action"` (`"account_payment"`). Pass both `"row"` and `"column"` for exact grid placement, or omit both to auto-flow across your store's configured columns. |
| `tiles_mode` | `"replace"` or `"merge"` | Default `"replace"`. `"merge"` keeps existing tiles on the menu and places new tiles into the next open grid cells. |
| `replaces_choice` | item ID | Converts an existing `choice` item (or an entire nested choice tree) into a layered quick menu in one atomic import (details below). |
| `shortcut_code` | item ID | Optional register shortcut code exported on converted menus so snapshots round-trip cleanly into a fresh store without losing shortcut behavior. Rejected if any live or incoming product or barcode owns that code. |

##### Converting choice trees into layered quick menus

If your store has older nested choice items (such as **Feed → Chicken → Layer
Pellets 50#**) and you want touchscreen menus instead, declare one `quick_menu`
per choice with `replaces_choice`:

```json
{
  "format": "ohretail.catalog",
  "version": 1,
  "mode": "upsert",
  "records": [
    { "kind": "quick_menu", "id": "FEED", "replaces_choice": "FEED" },
    { "kind": "quick_menu", "id": "CHICKEN", "replaces_choice": "CHICKEN" }
  ]
}
```

When you apply the import, Oh! Retail:

- **Inherits names and options automatically** when `name` or `tiles` is omitted,
  turning any child choice converted in the same file into a submenu link tile
  (and warning if a choice option had `qty != 1`, since quick-menu tiles always
  ring up quantity 1).
- **Rewires existing menu tiles** pointing at the converted choice into submenu
  links at the exact same `(row, column)`.
- **Keeps sales history intact:** hides the retired choice from the menu item
  palette and removes its old choice options and barcodes, while preserving the
  underlying item row for past receipts and reports.
- **Protects active work:** blocks conversion if an unconverted parent choice
  still references the choice, if the choice or any of its barcodes (including
  Do It Best vendor numbers) appears on an open draft receiving invoice, or if
  its code is owned as a barcode by another live product.

### Validation and safety rules

- **Strict fields:** Unknown or misspelled field names — including inside
  nested objects like `volume`, `skus`, `vendors`, `payment`, `discount`, and
  `tiles` — are rejected so a typo can never silently turn a price, tier, or
  menu tile into an unintended value.
- **Plain JSON numbers:** Prices, costs, and quantities are JSON numbers (for
  example `1.49`, not `"1.49"`). Money accepts up to 2 decimals for prices and
  4 for costs; quantities accept up to 3 decimals.
- **No barcode hijacking:** Importing a new item, alternate SKU, or quick-menu
  shortcut never steals a barcode already owned by another item or menu
  shortcut.
- **No submenu cycles:** Linking quick menus in a loop (such as `A → B → A` or
  a self-link) is rejected during preview.
- **Choice barcode consistency:** When a choice claims a UPC-E or UPC-A
  barcode, all UPC-E/UPC-A variants of that code stay routed to the choice so
  scanning either barcode form behaves the same way at checkout.
- **No-op safety:** Re-importing an identical file makes zero database writes.

## Syncing between stores and barcode lookup

Linked Oh! Retail stores can pull catalog updates from one another and look up
unknown barcodes on **Back Office → Store catalog sync** (`/catalog/sync`).

1. Pair the two stores on **Back Office → Partner links** first.
2. Open **Back Office → Store catalog sync**, expand **Configure sync scopes,
   conflict policy & lookup priority** on a linked store (administrator only),
   and choose:
   - **Sync direction** — **One-way inbound**, **One-way outbound**, or
     **Bidirectional**.
   - **Conflict policy (for inbound sync)** — **Review conflicts** (required
     for bidirectional links) or **Remote wins** (one-way inbound only).
   - **Pricing role when exposing exports / lookups** — **Suggested prices
     only (hide private costs)** or **Authoritative sister-store prices &
     costs**.
   - **Unknown-barcode lookup priority** (`0` disables lookup; higher numbers
     are queried first), accepted/exposed scopes, and an optional **Department
     map** (one `remote_dept=local_dept` per line, such as `BEV=drinks`).
3. Choose **Save sync settings**.
4. Choose **Preview sync from …** to pull a snapshot and compare it against
   the last synced baseline.
5. For any conflicts or blocked records, choose how to handle them (leaving a
   conflict unchecked keeps your store's current value for now), review your
   choices under **Active selections**, choose **Re-preview with selections**,
   and then **Apply sync**.

Each store keeps its own item IDs. Retail barcodes (UPC-E, EAN-8, UPC-A,
EAN-13, GTIN-14) match automatically across stores; internal non-barcode IDs
are never auto-linked unless both stores already hold an identical record or an
operator confirms the link.

### Unknown barcode lookup

When a linked store has a **Lookup priority** above `0`:

- On **Store catalog sync**, paste up to 100 retail barcodes into **Unknown
  barcode lookup** and choose **Look up barcodes** to preview and import matches
  (including full choice subgraphs) without overwriting existing items.
- On **New item**, choose **Look up barcode from linked stores** to prefill an
  unknown product's name, vendor, mapped department, and price.

Scale-priced barcodes and store-internal codes are never sent to peer stores.

## Store API, MCP, and CLI endpoints

| Endpoint / command | Purpose |
| --- | --- |
| `GET /api/catalog/v1/schema` | Download the embedded JSON Schema (also at [/schemas/ohretail.catalog.v1.schema.json](/schemas/ohretail.catalog.v1.schema.json)). |
| `GET /api/catalog/v1/context` | Download your store's departments, categories, product groups, deposit items, and vendors (session or `pos_ai_` token). |
| `GET /api/catalog/v1/items` | Search existing items and choices by `q`, `dept`, or `barcode` (session or `pos_ai_` token). |
| `GET /api/catalog/v1/starter-pack` | Download a combined store context + sample items + authoring rules bundle (session or `pos_ai_` token). |
| `POST /api/catalog/v1/validate` | Dry-run validate a catalog document without saving (session or `pos_ai_` token). |
| `POST /api/catalog/v1/drafts` | Validate and stage a pending draft for human review, returning its `review_url` (session or `pos_ai_` token). |
| `POST /api/catalog/v1/mcp` (or `/mcp`) | Streamable HTTP MCP server exposing `catalog_context`, `catalog_search`, `catalog_validate`, and `catalog_stage_import` (`pos_ai_` bearer token). |
| `GET /catalog/export` | Download a `.json` or `.ndjson` export from your store session. |
| `GET /api/catalog/v1/export` | Stream a snapshot `.ndjson` export to a paired store (partner bearer token). |
| `POST /api/catalog/v1/import` | Token-verified catalog apply (`plan_token=...`, signed-in employee session only; returns `403` for `pos_ai_` tokens). |
| `GET` / `POST /api/catalog/v1/lookup` | Query a paired store for 1–100 retail barcodes (partner bearer token). |
| `run-app catalog context\|schema\|export\|validate\|import` | Local CLI commands for validation, scripting, and offline testing. |
