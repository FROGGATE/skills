# Data endpoints

## POST /dynamic-tables/get-active-tables

Returns all tables visible to the current key, with their column structure and statuses. All body fields are optional — send `{}` to fetch every accessible table.

```json
{
  "tableId": 25,
  "nameFilter": "zamě",
  "verbose": false
}
```

- `tableId` — return only this table.
- `nameFilter` — case-insensitive substring filter on the section name (the table's menu item name, returned as `mainMenuName`); a match on the name of a menu group returns every section in that group. `%` and `_` are matched literally. Useful when the company has many tables.
- `verbose` — default `true`. When `false`, the response omits `statuses`, `columns` and `actions` and returns only the table identifiers and menu names. Much cheaper when you only need to locate a section by name; once you have the right `tableId`, call again with the default `verbose` to get the full structure.

```json
{
  "tables": [
    {
      "tableId": 10,
      "menuPath": "Menu 1 - Menu item",
      "mainMenuName": "Menu item",
      "submenuName": "Menu 1",
      "statuses": [{ "id": 1, "name": "New", "tabView": "table" }],
      "columns": [
        { "id": 110, "name": "Name", "type": "text", "valueFormat": "string", "editable": true, "possibleValues": null },
        { "id": 111, "name": "Category", "type": "selection", "valueFormat": "integer", "editable": true, "possibleValues": { "1": "Option A" } },
        { "id": 112, "name": "Price", "type": "float", "valueFormat": "number", "editable": true, "possibleValues": null },
        { "id": 113, "name": "Due", "type": "date", "valueFormat": "date", "editable": true, "possibleValues": null },
        { "id": 114, "name": "Department", "type": "from_other_table", "valueFormat": "integer", "editable": true, "possibleValues": null, "linkedTableId": 22, "linkedColumnId": 305 }
      ]
    }
  ]
}
```

Each status is one tab of the section, and `tabView` says how that tab displays its data: `table` = a plain table, `kanban` = a board whose columns are statuses. Treat `tabView` as an open vocabulary — further display types may be added. A status carrying `kanbanParentStatusId` instead has **no tab of its own**: it is a column of the board given by that ID, and the label the user sees on screen is its `kanbanColumnName`, not `name` (the board's own status is also the board's first column and carries `kanbanColumnName` too). So when matching a user's wording like "move it to Done" against a section that has a board, match against `kanbanColumnName` — and remember that moving a card between board columns simply changes the record's status. Rarely, a status carries neither `tabView` nor `kanbanParentStatusId`: it has no tab of its own and is on no board.

Each column carries both `type` (high-level kind) and `valueFormat` (the JSON shape to send in `insert-table-row` / `update-table-row`):

| `type` (column kind) | `valueFormat` (how to send the value) | Example value in request |
|---|---|---|
| `varchar` | `string` (short plain text, at most 200 characters — a longer value is cut off) | `"Prague"` |
| `text` | `string` (interpreted as **HTML** — see below) | `"<p>Some text</p>"` |
| `float` | `number` (JSON number, **no quotes**) | `42.5` |
| `date` | `date` (JSON string `YYYY-MM-DD`) | `"2024-01-15"` |
| `datetime` | `datetime` (JSON string `YYYY-MM-DD HH:MM:SS` in Czech local time, Europe/Prague; a time with a zone — `Z` or `±HH:MM`, also the form row reads return — is converted to it) | `"2024-01-15 09:30:00"`, `"2024-01-15T08:30:00Z"` |
| `selection` | `integer` (option id from `possibleValues`) | `1` |
| `user` | `integer` (FROGGATE user id, a JSON integer — a string of digits is refused) | `65` |
| `from_other_table` | `integer` (row id from the linked section) | `88` |
| `int` | `integer` (the record's own ID number) | `7` |
| `image` | `object` — read-only, see below | — |

System columns use the same vocabulary, by the kind of value they hold: "who added" reports as `user` / `integer` (read like any user column), cumulative columns as `text` / `string`, "time added" and "time the status was set" as `datetime`. Whether any column is writable is decided by its `editable` flag, not by its type.

For dropdowns (`type: selection`), the integer is the option id from the `possibleValues` map, not the option label.

A link column (`type: from_other_table`) is **not** a dropdown: it has no `possibleValues` and no options to add. It carries two extra fields instead — `linkedTableId` (the section it points at) and `linkedColumnId` (which column of that section is shown) — and the value you send is a **row id from `linkedTableId`**, which you get with `get-table-rows` on that section. Send it as a whole number (`88`) or as a string of digits only (`"88"`, surrounding spaces are ignored); anything else — a decimal (`88.5`, `88.0`), other text, a list or `true`/`false` — is refused with an error quoting the value. `null` clears the link. Either field is `null` while the link is not fully configured.

> **Changed:** link columns used to be reported as `type: "selection"`. If you branch on `type`, add the `from_other_table` case; `valueFormat` was and stays `integer`, so nothing about sending values changes.

> **Changed:** the auto-filled column of who created the record used to be reported as `type: "text"` and read back as the bare user ID in `value`. It is now `type: "user"` and reads like any user column: `value` holds the name, `valueId` the ID, both `null` on a record the system created. Unlike a user column it is never writable: `editable: false` with `notEditableReason: columnTypeIsNeverWritableByApi`.

Image columns (`type: image`) are **read-only** — the file is uploaded in the app, and `insert-table-row` / `update-table-row` reject them. Reading a row returns an object describing the stored file, or `null` when the cell is empty:

```json
{ "fileName": "photo.jpg", "size": 48213, "width": 300, "height": 180 }
```

**Long-text (`text`) columns store HTML.** The string you send is interpreted as HTML and sanitized server-side. Plain text is accepted (auto-wrapped in a paragraph on save), but any markup outside the allow-list is stripped. Before writing a non-trivial value, see the full tag/attribute allow-list and required patterns (paragraphs, checklists, code blocks, images) in [`text-column-html-format.md`](text-column-html-format.md) next to this file.

For a scope-restricted key the response is **already filtered** — only allowed tables, allowed columns and allowed statuses appear. Treat what you get back as the full view available to this key.

Each table also carries an `actions` array — the table actions this key may execute via `run-action` (see below), with their IDs, limits and allowed statuses. Empty for most keys.

Each column also carries an `editable: boolean` flag. Columns where `editable` is `false` are read-only over the API — typically auto-filled values (formulas, sums, paired non-editable columns, link-driven date fills) or columns the current key has no write permission on. `insert-table-row` and `update-table-row` reject any `columnsData` entry pointing at such a column.

A non-editable column also carries `notEditableReason`, and the reason decides what you can do about it. `filledByFormula`, `filledByAutomaticSeries`, `composedFromOtherColumns`, `filledBySumFromLinkedSection`, `valueTakenFromLinkedRecord`, `filledByDateDifference` and `filledByDateFromLinkedRows` mean the section **computes** the value, so no key can ever write it — to change it, write the columns it is derived from. `columnTypeIsNeverWritableByApi` (the columns the system fills itself — who created the record, when, the status change time, the record ID — and image columns) and `writingThroughApiDisabledForThisColumn` are properties of the column itself. Only `callerHasNoEditPermissionForThisColumn` and `columnIsOutsideTheApiKeyWriteScope` are about **your key**, so the same column may be writable for another key. Never present a computed column to the user as a broken configuration.

A column that takes its value from a linked record and is set to let users edit that value (column setting `pairedToColumnEditable`) keeps a value you write into it — a value, `0` or `null` — and later changes of the linked record no longer overwrite it. Writing back the value the column already holds changes nothing: it stays linked, so reading a row and sending it back whole does not freeze its linked columns. Sent together with a different linked record, the value is kept even when it equals the stored one. A user-type column taken from a linked record is `editable` even without that setting; there a later change of the linked record overwrites what you wrote, and the rest of this paragraph does not apply. The one exception: `null` sent in the same call as the link column (the "record from another table" column it is taken through) means "take the value from the linked record", on insert and update alike, so sending the same upsert twice gives the same result. To put the linked value back on an existing row, send `null` together with the link column; leaving the column out of an update keeps what is stored. A column set to update only in some statuses takes nothing over for a row in another status — such a call leaves its value unchanged.

> **New:** `notEditableReason` is sent alongside `editable: false` (absent when the column is writable).

## POST /dynamic-tables/insert-table-row

```json
{
  "tableId": 25,
  "statusId": 1,
  "columnsData": [
    { "columnId": 110, "value": "Some text" },
    { "columnId": 112, "value": 42.5 },
    { "columnId": 113, "value": "2024-01-15" },
    { "columnId": 111, "value": 1 }
  ],
  "updateOnDuplicateColumnId": 110,
  "files": [
    { "fileName": "document.pdf", "base64file": "JVBERi0x...", "note": "Optional note", "fileCategoryId": 4 }
  ]
}
```

- `statusId` is required; use the status ID from `get-active-tables`.
- `value`'s JSON type depends on the column's `valueFormat` (see the table in `get-active-tables` above): string for text/date/datetime, JSON number for float, JSON integer for selection/link/user. Sending a JSON string for a number column is rejected with "Value of column ID … must be float or int".
- `updateOnDuplicateColumnId` makes it an upsert — if a row already has this column value, that row is updated instead of inserting a new one. The column whose ID is referenced here must also be present in `columnsData`. When no single column tells the records apart, give a list (`[113, 111, 110]` — a date, a link and a text together): a row matches when it holds the same values in all of them. Because an upsert reaches into an existing row, it is refused (403) for public keys and per-user login-flow keys (see "Public website" in `access-model.md`); use a backend or full-access key for upserts.
- `onDuplicate: "skip"` leaves a matching row as it is and writes nothing, no file either — use it to insert each record only once when the same data may come again. Left out, or set to `"update"`, it writes the columns sent into the matching row. Send `onDuplicate` only together with `updateOnDuplicateColumnId`; without it the request is rejected (`INVALID_PARAMETER`).
- `files` is optional; base64-encoded file content. `fileCategoryId` is optional too and files the attachment into one of the section's file categories; omit it to leave the file uncategorised.
- For login-flow keys: the table's user-link column (the `from_other_table` column pointing to the user table) is auto-filled with the logged-in user's row id; any value the client sends for that column is ignored. A shared section is read-only, so inserting into it is refused.

Response `data`:
```json
{
  "rowId": 123,
  "files": [{ "fileName": "document.pdf", "fileId": 10, "fileCategoryId": 4 }],
  "updatedColumns": { "110": { "originalValue": "old", "newValue": "new" } }
}
```

`updatedColumns` stays empty (`{}`) unless an upsert matched a row and changed it. `duplicate` is there only when the upsert found an existing row: `"updated"`, or `"skipped"` when `onDuplicate: "skip"` left it (then `rowId` is that row).

## POST /dynamic-tables/insert-table-rows

Use it when the integration writes many records of one table at once — an import, a periodic sync, a queue of changes collected on your side. Up to 100 rows per request, each row being the `insert-table-row` body without `tableId` and `files`:

```json
{
  "tableId": 25,
  "rows": [
    { "statusId": 1, "updateOnDuplicateColumnId": 110, "columnsData": [{ "columnId": 110, "value": "ORDER-1001" }, { "columnId": 112, "value": 42.5 }] },
    { "statusId": 1, "updateOnDuplicateColumnId": 110, "columnsData": [{ "columnId": 110, "value": "ORDER-1002" }, { "columnId": 112, "value": 7 }] }
  ]
}
```

- Every row gets its own result in `data.rows` (same order, `index` from 0): `status`, `errorCode`, `statusInfo`, `rowId`, `updatedColumns` and, when the upsert found a row, `duplicate`. A failed row does not stop the others, and the request itself answers `status: "ok"` whenever the rows were processed — so always check each row, and re-send only the rows marked `error` once their cause is fixed.
- The whole request is refused (and nothing is written) only for a broken body, more than 100 rows, an unknown table or a key that may not write into it.
- Give every row an `updateOnDuplicateColumnId` keyed by your own record id. Then a request that timed out half way can simply be sent again: rows already written are updated, not duplicated. Without it, re-sending creates duplicates.
- Two rows with the same upsert value in one request are written in order: the later one wins, with `onDuplicate: "skip"` the first one.
- `data.okCount` counts the rows without an error; `data.skippedCount` says how many of them `onDuplicate: "skip"` left as they were, so the rows actually written are `okCount - skippedCount`.
- A request of 100 rows into a table that runs automations on new rows can take tens of seconds — set the client timeout accordingly, and keep one request in flight per table rather than many in parallel.
- Public keys and login-flow keys cannot use it; files are attached with `insert-table-row`.

## POST /dynamic-tables/update-table-row

```json
{
  "tableId": 25,
  "rowId": 123,
  "update": {
    "statusId": 2,
    "columnsData": [{ "columnId": 110, "value": "Updated value" }],
    "insertFiles": [
      { "fileName": "new.pdf", "base64file": "JVBERi0x...", "note": "Optional note", "fileCategoryId": 4 }
    ],
    "updateFiles": [
      { "fileId": 10, "fileCategoryId": 4 }
    ]
  }
}
```

- `rowId` is required.
- All fields inside `update` are optional; send only what changes.
- **Deleting a row:** there is no separate delete endpoint. To delete, call this endpoint with `update.statusId = 0` — that is the system-wide soft-delete convention.
- `updateFiles` refiles files already attached to this row into another file category — send `fileCategoryId: null` to clear it. The file content is never touched, and a file of another row is refused. Use `get-table-rows` for the file ids.
- For login-flow keys: the server checks the row's user-link column matches the logged-in user; otherwise 403. Cross-user updates are impossible. A shared section is read-only, so updating it is refused.

Response `data`:
```json
{
  "files": [{ "fileName": "new.pdf", "fileId": 11, "fileCategoryId": 4 }],
  "updatedFiles": [{ "fileId": 10, "fileCategoryId": 4 }],
  "updatedColumns": { "110": { "originalValue": "old", "newValue": "updated" } }
}
```

`updatedColumns` lists, of the columns you sent (and the status), those whose stored value the call changed — a value sent unchanged is not listed, and a column the section recomputes on its own is never listed, nor is one an API key uses as its password or access token column. Both values are the stored ones, in the column's own type (string, number or null; dates and date-times in ISO 8601). A date-time is stored to the second; one sent without seconds is stored with `:00`.

## POST /dynamic-tables/update-rows-by-filter

Use it when the same change goes to many rows — every order of a status gets a value, a column is copied into another, empty cells get a default. Each changed column gets a fixed `value` (`null` empties it) or `fromColumnId` (the value of another column of the same row), optionally `onlyEmpty`; `statusId` moves the rows. A value that differs per row is `update-table-row`'s. It never deletes.

```json
{
  "tableId": 25,
  "filter": { "status": 15 },
  "changes": [
    { "columnId": 123, "value": "Shipped" },
    { "columnId": 125, "fromColumnId": 124, "onlyEmpty": true }
  ],
  "expectedRows": 1200
}
```

- `expectedRows` is required to start: how many rows the update is to change, agreed with whoever asked for it. When the filter selects another number, nothing is written and the answer is `ROW_COUNT_MISMATCH` with the right number in `data.rowCount` — show it, and call again with it once confirmed.
- Each call works about 20 seconds. While `data.done` is `false`, call again with only `{ "operationId": "…" }` from the previous answer, until it is `true`. Nothing runs between the calls: an update you stop calling stays half done. An `operationId` lasts an hour from its last call, only for the key that started it.
- Set the client timeout well above 20 seconds and send the parts one after another — a second call while one runs is `OPERATION_RUNNING`.
- The update keeps the rows the filter selected at the start; rows added later are not changed, and a row the filter no longer selects at its turn is skipped (`skippedRows`). Every row is written as by `update-table-row`; a refused row is counted in `failures` with its reason, the rest go on.
- At most 50 000 rows and 20 changed columns. Public keys and login-flow keys cannot use it.

A method for the backend client of `references/client-code.md`:

```typescript
async updateRowsByFilter(body: object): Promise<{ updatedRows: number; failedRows: number; skippedRows: number }> {
  let request: object = body;
  for (;;) {
    const res = await fetch(`${this.baseUrl}/dynamic-tables/update-rows-by-filter`, {
      method: "POST",
      headers: this.headers,
      body: JSON.stringify(request),
    });
    const json: FgApiResponse<{ operationId: string | null; done: boolean; updatedRows: number; failedRows: number; skippedRows: number }> = await res.json();
    if (json.status !== "ok") throw new Error(json.statusInfo ?? "API error");
    if (json.data!.done) return json.data!;
    request = { operationId: json.data!.operationId };
  }
}
```

## POST /dynamic-tables/get-table-rows

```json
{
  "tableId": 25,
  "parameters": {
    "limit": 100,
    "page": 1,
    "order": "DESC",
    "returnColumns": [110, 111]
  },
  "filter": {
    "status": 1,
    "id": 26,
    "columnsValues": { "110": "Prague", "111": null },
    "columnsNotNull": [112],
    "conditions": [
      { "columnId": 113, "operator": "between", "value": ["2026-09-01", "2026-09-30"] },
      { "columnId": 114, "operator": "gt", "value": 1000 }
    ]
  }
}
```

- `parameters.limit` — records per page (default 100).
- `parameters.page` — page number (default 1).
- `parameters.order` — `"ASC"` or `"DESC"` (default `"DESC"`); with `orderBy`, the direction of that column's values.
- `parameters.orderBy` — optional column ID to order the records by its value; records with the same value follow their ID in the same direction, so pages never overlap. Empty cells come first with `ASC`. Takes a text, number, ID, date, date-and-time, time-added, status-change-time or selection column (by the option's name); a user, "who added", link, long-text or image column, or one the key cannot read, is refused with `INVALID_PARAMETER`.
- `parameters.returnColumns` — optional array of column IDs. If set, each row's `columns` map contains only these columns; if omitted, all columns the key can see are returned. Inaccessible / unknown IDs are ignored.
- `filter` — optional; all conditions combined with AND. Keys in `columnsValues` are column IDs as strings (surrounding spaces are ignored; a key made of anything else than digits is refused); a value matches that exact value — text for a text column, the option's name or ID for a selection column, a number for a number, user or link column (a number given to a text column is compared as a number and matches the wrong rows), a date `YYYY-MM-DD` for a date column, and for a date-and-time column a date (the whole day) or `YYYY-MM-DD HH:MM:SS` (the form a read returns, with `T` and a time zone, is accepted too) — any other value for a date column is refused with `INVALID_PARAMETER`, except an empty text and a zero date (`0000-00-00`), which are not checked as a date and are compared as sent — and a `null` value matches empty cells (IS NULL). `columnsNotNull` is a list of column IDs that must be non-empty (IS NOT NULL). A filter may use only columns the key can read — a column outside the key's read scope (or one the key's user may not see) is refused with an error naming it, never silently ignored. A column of a section this table links to (through a `from_other_table` column) filters through that link, and only linked records the key can read count: those in the statuses the key allows for that section, never deleted ones. Such a column is usable when it is the link's display value (the `valueDisplay` a read returns for that link) and the key reads the link column, or otherwise when the key may read the linked section — for a signed-in user only a shared section. `filter` must be an object; an empty list (`[]`) counts as no filter.
- `filter.conditions` — conditions with an operator, for what an exact match cannot say: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `between` (`[from, to]`, both included; on a number or a date `from` after `to` is refused, not answered with nothing), `in` / `notIn` (a list; on a text column the whole text must equal a value), `contains` (a text, or a list of texts — a row matches when its text contains any of them; case and diacritics are ignored, so `dvorak` finds `Dvořák`), `notContains` (contains none of them), `empty`, `notEmpty` (no `value`). `neq`, `notIn` and `notContains` also match empty cells. `wholeWord: true` on `contains` / `notContains` matches each text only as whole words (`Pro` finds `Kit-Pro`, not `Profil`), at most 100 texts times columns in all such conditions of one read together. `null` in the list of `in`, `notIn`, `contains` or `notContains` stands for an empty cell: `contains ["test", null]` finds the cells containing `test` and the empty ones, `notContains ["test", null]` the filled ones not containing it. `columnIds` (up to 20) instead of `columnId` checks several columns in one condition: a row matches when one of them does — `{ "columnIds": [101, 102, 103], "operator": "contains", "value": "novak" }` looks in the name, the e-mail and the phone —, and with `neq`, `notIn`, `notContains` when none of them holds the value. `valueColumnId` instead of `value` compares with another column of the same row (`eq`, `neq`, `gt`, `gte`, `lt`, `lte`): `{ "columnId": 129, "operator": "gt", "valueColumnId": 130 }` is "finished after the deadline". Numbers compare with numbers, dates and dates with time with each other (a date against a date with time compares days), and with `eq` / `neq` only, short texts, users, links to the same table or selections with their own kind; an empty cell on either side matches only `neq`. A list of values to find (`in`, or `contains` with a list) is answered with `parameters.unmatchedValues` — per such condition (`columnId`, or `columnIds` for several columns, `operator`, `values`), the values no matching row contains, across all pages (a `null` of the list never appears there); use it instead of comparing the returned rows with your list. On a date-and-time column a bare date `YYYY-MM-DD` means the whole day, so `between ["2026-09-01", "2026-09-30"]` includes the evening of the 30th. A selection takes option IDs (a number, or the same digits as text — the keys of `possibleValues` are strings) or option names; a value that is neither is refused, a user or who-added column user IDs, a link column row IDs, and these take `eq`, `neq`, `in`, `notIn`, `empty`, `notEmpty`, plus `contains` / `notContains`, which search what the column shows (an option's name, a user's name, the link's `valueDisplay` in a read; a link that shows a number, a date or nothing refuses them with `INVALID_PARAMETER`). `compareBy: "display"` makes the other operators compare what these columns show too, not IDs — `{ "columnId": 104, "operator": "in", "value": ["Jan Novák", "Petr Dvořák"], "compareBy": "display" }` finds the rows linking to either customer, and a link showing an order number is matched by that number with `eq`, the ranges or `between`; a selection then takes option names only, a user column whole names. `compareBy: "id"` takes IDs only. Left out, the comparison is by ID as described above. The same read rule as for `columnsValues` applies, a column of a linked section included. An operator the column's type does not take is refused with `INVALID_PARAMETER` naming the ones it does.
- `linkedFrom` / `notLinkedFrom` — the other direction of a link, for questions like "customers without an order this year" or "shipments with an open complaint": the row has / has no record in another table that points to it. `columnId` is that table's link column to this one (`linkedFrom` of this table in `get-active-tables` lists them), no `value`; optional `conditions` (on that table's own columns, the operators above) and `status` (its status IDs) narrow which records count — `{ "columnId": 7458, "operator": "notLinkedFrom", "conditions": [{ "columnId": 7460, "operator": "gte", "value": "2026-01-01" }] }`. Only records in the statuses the key reads there count, never deleted ones. The key must be able to read that table as a whole (a signed-in user only a shared table) and every column used; anything else is refused with an error naming the column.
- **Totals, counts, averages or a chart:** use `aggregate-table-rows` below, not a loop over the pages adding rows up in your code.
- For login-flow keys: only the user's own rows are returned regardless of filter; the password column on the user table is stripped. A shared section returns all its rows in the allowed statuses to every signed-in user.
- For all keys with a scope-restricted backing key: only allowed columns appear in each row, and `files` is empty unless file read is enabled on the table.
- In a section that restricts who sees which file categories, `files` lists only files of the categories the key's user may open in the app — for every key, full access included.

Response `data`:
```json
{
  "parameters": { "pages": 5, "rows": 437 },
  "rows": [
    {
      "id": 1,
      "status": 1,
      "columns": {
        "110": { "columnId": 110, "value": "Some text", "valueId": null, "valueDisplay": null },
        "111": { "columnId": 111, "value": "Option A", "valueId": 1, "valueDisplay": null }
      },
      "files": [
        {
          "fileName": "document.pdf",
          "fileId": 10,
          "type": "standard",
          "fileCategory": { "id": 4, "name": "Contract" },
          "temporaryDownloadUrl": "https://client.froggate.cloud/record-file-download/file?...",
          "publicUrl": "https://cdn.froggate.cloud/..."
        }
      ]
    }
  ]
}
```

`parameters.rows` is the total number of rows matching the filter (across all pages), `parameters.pages` the number of pages at the requested `limit`.

`valueId` is set for `selection` columns (the option's ID, `value` holds its name) and `user` columns (the user's ID, `value` holds their name — including the auto-filled column of who created the record, empty on a record the system created). `valueDisplay` is set for `from_other_table` columns: `value` holds the linked record's ID and `valueDisplay` that record's displayed column — the same value a filter through the link matches. In every other case both are `null`.

**Files of a record.** The `files` list is populated only when the key has **file read** enabled on that table (see "Files on a record" in `access-model.md`); otherwise it is empty. Each file carries two addresses:

- `temporaryDownloadUrl` gives the file with a plain GET request, without the `Authorization` header — from your server, in the user's browser or from a script on your page (`fetch`). It stops working 60 minutes after the read and until then works for anyone who has it: always take it from a fresh read, never store it, send it on or write it into saved HTML, an e-mail or a cache.
  - **A download button:** when the user clicks, read the record again (`filter.id`) and open the link from that answer, e.g. `window.location.href = file.temporaryDownloadUrl` — the browser saves the file and the page stays (should the download fail, the browser shows the error answer below in place of the page). A link rendered with the list would be dead in a page left open for longer than an hour.
  - **An image shown on a page:** a page that reads the records each time it opens can show their images. Load the content into the page, so it stays for as long as the page is open: `const response = await fetch(file.temporaryDownloadUrl); if (response.ok) img.src = URL.createObjectURL(await response.blob());`. Every file comes as `application/octet-stream`, so an SVG needs the blob's type set: `new Blob([await response.arrayBuffer()], { type: 'image/svg+xml' })`, shown in `<img>` only. A PDF goes the same way, as an `ArrayBuffer`, into a PDF viewer library. The address differs with every read, so the browser caches nothing — for many images or a public website use `publicUrl`.
  - An expired link answers HTTP 410 with `error` `LINK_EXPIRED`, a link to a file deleted or replaced since HTTP 404 with `LINK_NOT_VALID`. Any other failure, such as HTTP 503 with `FILE_NOT_AVAILABLE`, does not mean the file was deleted — try again later, a few times at most.
  - Because the link changes with every read, leave it out when you compare two reads to find what changed.
- `publicUrl` is a lasting address that opens for anyone who knows it, directly in `<img src=…>` / `<video src=…>`. It is set only for an image, a video or a PDF that a person made public in FROGGATE — at the file (**Vytvořit veřejný odkaz**, *Create public link*, with a chosen validity) or for every file uploaded to the section, optionally only of chosen file types (**Automatický veřejný odkaz**, *Automatic public link*, in the section's file settings) — and is `null` for any other file and once the validity ends.

## POST /dynamic-tables/aggregate-table-rows

Figures over the rows of a table computed on the server — per column the sum, average, minimum, maximum and the number of filled cells, plus row counts — optionally grouped. It covers dashboards, report numbers and charts in one call whatever the size of the table; reading every row through `get-table-rows` to add them up does not scale and costs quota.

**Which keys:** a backend key, a login-flow key (the signed-in user's own rows) and the temporary key an application receives inside a FROGGATE section (`fgs_temp_…`, with the scope of the key it was issued from). A public key gets **403** — it may only read and insert rows, so a public website shows figures computed by your backend, not by the browser.

```json
{
  "tableId": 25,
  "columns": [114],
  "groupBy": [{ "columnId": 113, "dateBucket": "month" }, { "status": true }],
  "orderBy": { "function": "sum", "columnId": 114, "direction": "DESC" },
  "limit": 100,
  "filter": {
    "conditions": [{ "columnId": 113, "operator": "between", "value": ["2026-01-01", "2026-12-31"] }]
  }
}
```

- `columns` — the columns to compute figures for. Each comes back with every figure its type has: a number `sum`, `avg`, `min`, `max`, `filled`; a date or date and time `min`, `max`, `filled`; anything else `filled`. Without `columns` only row counts come back.
- `groupBy` — up to two items: `{ "columnId": … }` (a date or date-and-time column takes `dateBucket`: `day` — the default —, `week`, `month`, `quarter`, `year`) or `{ "status": true }`. A long-text or image column cannot be grouped by.
- `orderBy` — orders the groups by a figure (`count`, or `sum` / `avg` / `min` / `max` / `filled` of a column in `columns`) instead of by their values; with `limit` it gives a top list, also over more than 10000 groups (then `groupCount` is absent).
- `limit` — groups to return (default 100, max 1000).
- `filter` — the same filter as `get-table-rows`; the figures cover exactly the rows `get-table-rows` would return with it, with the same key scope (for a signed-in user their own rows).

Response `data`:
```json
{
  "tableId": 25,
  "rowCount": 1250,
  "columns": [{ "columnId": 114, "sum": 184250.5, "avg": 147.4, "min": 12, "max": 9800, "filled": 1250 }],
  "groupBy": [{ "columnId": 113, "dateBucket": "month" }, { "status": true }],
  "groupCount": 24,
  "truncated": false,
  "groups": [
    {
      "keys": [{ "value": "2026-01" }, { "id": 1, "value": "New" }],
      "rowCount": 104,
      "columns": [{ "columnId": 114, "sum": 15320, "avg": 147.31, "min": 20, "max": 900, "filled": 104 }]
    }
  ]
}
```

`rowCount` and `columns` at the top are the totals over all matching rows, whatever `limit` returned. A group's `keys` follow `groupBy`: a period (`2026-09-30`, `2026-W39`, `2026-09`, `2026-Q3`, `2026`), a selection's option name, a user's name (user and who-added columns), a linked row's display value or a status name, with `id` for a selection, user, who-added, link and status; an empty cell is `"value": null`. A figure a type does not have is absent; `sum`, `avg`, `min`, `max` are `null` when no cell is filled.

Errors to handle: `AGGREGATION_TIMEOUT` — the aggregation ran too long and was stopped; split it into smaller parts (one call per year or quarter with a date range) and combine the results — sums, counts, minimum and maximum combine exactly, an average is the combined sum divided by the combined `filled` — or group more coarsely. Never show a figure for a narrower part as the answer to the whole question. `TOO_MANY_GROUPS` — more than 10000 groups without `orderBy`; for a top list add `orderBy` and `limit`, otherwise group by something with fewer distinct values. `TOO_MANY_REQUESTS` — the same caller has other aggregations running; retry after they finish. A column the key may not read is refused with HTTP 403 naming it.

## POST /dynamic-tables/insert-column-selection-value

Adds a new option to a `selection` column. Idempotent on the value name. Rejected on any other column type — a `from_other_table` column has no options; to widen what it accepts, insert a row into its `linkedTableId` section instead.

```json
{ "tableId": 25, "columnId": 111, "value": "New option" }
```

Response `data`:
```json
{ "valueId": 42 }
```

**Backend-only.** Public and login-flow keys get 403.

## POST /dynamic-tables/run-action

Executes a configured table action (e.g. generating PDF labels) on one or more rows — the same operation a user triggers from the table, with the same configuration. The caller only picks the rows; what the action does is defined entirely by its configuration in the section settings.

```json
{ "actionId": 123, "rowIds": [45, 46], "count": 4 }
```

- `actionId` — the action to run. The actions your key may execute are listed per table in the `actions` field of `get-active-tables`. Each entry carries: `actionId`, `name`, `resultType` (`file` / `message`), `fileType` (file extension, `null` for `message` actions), `acceptsCount`, `maxRows` (most row ids in one call) and `allowedStatusIds` (statuses the action runs in; `null` = every status the key sees) — plus, **only when `acceptsCount` is `true`**, `maxCount` (highest allowed `count`) and `maxTotalItems` (cap on rows × count in one call).
- `rowIds` — rows to process. Every row must belong to the action's table, must not be deleted, and must currently be in a status the action is enabled for.
- `count` — optional, only for actions with `acceptsCount: true` (e.g. number of labels per row). Sending it to an action that does not accept it is an error, not ignored.

Response for a `file` action (one file covering all requested rows):

```json
{ "resultType": "file", "fileName": "labels.pdf", "fileType": "pdf", "contentBase64": "JVBERi0…", "processedRowIds": [45, 46] }
```

Response for a `message` action carries `message` (or a per-row `results` list, each `{ "rowId": …, "message": … }`) instead of the file fields.

**Partial failure (per-row actions only):** an action processing rows one by one may fail on some rows and succeed on others. The response then has `status: "error"` (HTTP 200) with `errorCode: "ACTION_PARTIALLY_FAILED"` — or `"ACTION_FAILED"` when every row failed — and, as the one exception to the envelope rule, `data` stays populated: `data.processedRowIds` lists the rows that ran (executed rows are never rolled back), `data.results` their results and `data.errors` the failures as `{ "rowId": …, "error": "…" }` with a human-readable reason per row. After a partial failure, re-send only the rows missing from `processedRowIds` — never the whole batch. A `file` action never fails partially: it either returns the complete file covering all requested rows or fails as a whole (plain `ACTION_FAILED` with `data: null`), so a partial-failure response never carries `contentBase64`.

**Scope refusals** answer HTTP 403 with a machine-readable `errorCode`: `ACTION_NOT_ALLOWED` (the action is not granted to your key, or the section allows it only to selected users and roles and the user your key belongs to is not among them), `TABLE_NOT_ALLOWED` (no read access to the action's table, or the table cannot be used with this key type), `ROW_STATUS_NOT_ALLOWED` (a row's current status is outside the key's table-level or per-action status list), `ROW_NOT_ALLOWED` (a row does not belong to the logged-in user).

**Which keys (run-action):** available to backend keys and login-flow keys (a login-flow key only on the logged-in user's own rows, never in a shared section). A **public key gets 403** — actions are never executable with an anonymous credential. A non-full-access key needs read access to the action's table and the action explicitly granted in **Settings → API → key detail → the allowed table's detail → Allowed actions**; a full-access key may run every API-enabled action. An action the section restricts to selected users and roles runs only when the user the key belongs to (for an integration, its API user) is among them — for a full-access key too; such an action is then missing from `actions`, and the user adds that user to the action's selection in the section settings. Only action types enabled for API execution by FROGGATE can be called at all — if an action the user needs is missing from `get-active-tables` `actions` even though it is granted, either its type is not API-enabled (there is no way to enable it from the integrator side) or the section restricts it to selected users and roles without the user the key belongs to (see above).
