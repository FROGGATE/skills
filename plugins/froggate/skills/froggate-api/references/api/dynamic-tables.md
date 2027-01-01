<!-- Generated from the FROGGATE OpenAPI specification (https://client.froggate.cloud/apidoc/api-bundled.yaml) — do not edit by hand. -->
# API reference: `/dynamic-tables/…`

Base URL: `https://api.froggate.cloud/v1/{companyId}` — replace `{companyId}` with the numeric company ID. Field names, types, allowed values and error codes below are exact.

Endpoints: `/dynamic-tables/get-active-tables` · `/dynamic-tables/insert-table-row` · `/dynamic-tables/insert-table-rows` · `/dynamic-tables/update-table-row` · `/dynamic-tables/update-rows-by-filter` · `/dynamic-tables/get-table-rows` · `/dynamic-tables/aggregate-table-rows` · `/dynamic-tables/insert-column-selection-value` · `/dynamic-tables/run-action`

## POST /dynamic-tables/get-active-tables

**Get active tables**

Get all tables and table data structure, allowed for your client account. All body fields are optional — send an empty `{}` to fetch every accessible table with full structure.

### Request body (`application/json`)

- `tableId` (integer) — If set, only the data of this table ID is returned. Example: `25`.
- `nameFilter` (string) — Case-insensitive substring filter on the section name (the table's menu item name, returned as `mainMenuName`). Wildcard characters `%` and `_` are treated literally. Useful when the company has many tables. Example: `zamě`.
- `verbose` (boolean) — If false, the response omits `statuses` and `columns` and returns only the table identifiers (`tableId`, `menuId`, `parentMenuId`, `timeCreated`) and menu names (`menuPath`, `mainMenuName`, `submenuName`). Much cheaper when you only need to locate a section by name. Default: `true`.

### Responses

#### 200 — OK response

Content type `application/json`:

- `status` (string) — Example: `ok`.
- `statusInfo` (string) — Null, or — when a listed section carries `linkedFrom` — a sentence on filtering its rows by the records linking to it (the `linkedFrom` / `notLinkedFrom` filter condition). Example: `null`.
- `errorCode` (string) — Example: `null`.
- `data` (object)
  - `tables` (array of object)
    - `tableId` (integer) — Unique table ID Example: `10`.
    - `menuId` (integer) — Menu ID of this section itself — it identifies the section in the sidebar, and is NOT the id of the group it sits in; that one is parentMenuId below. Example: `42`.
    - `parentMenuId` (integer, nullable) — Menu ID of the group this section is filed under, or null when the section sits at the top level. Example: `12`.
    - `timeCreated` (string, format date-time) — Time when this table was created
    - `menuPath` (string) — Full menu path of this table Example: `Menu 1 - Menu item`.
    - `mainMenuName` (string) — Section name Example: `Menu item`.
    - `submenuName` (string, nullable) — Name of submenu is section belongs to submenu Example: `Menu 1`.
    - `statuses` (array of object) — Available statuses for this table. Omitted when `verbose=false`. Each status is one tab of the section, except statuses that are columns of a kanban board and, rarely, a status with neither a tab nor a board — see `tabView` / `kanbanParentStatusId` below.
      - `id` (integer) — Unique status ID Example: `1`.
      - `name` (string) — Status name. For a status that belongs to a kanban board this is NOT what the user sees on screen — use `kanbanColumnName`. Example: `Status 1`.
      - `icon` (string) — Only when an icon is set (absent otherwise). The icon shown in the status tab to the left of its name — a Font Awesome 4 icon name without the `fa-` prefix. Example: `check-circle`.
      - `tabHint` (string) — Only when a hint is set (absent otherwise). The hint text shown next to the status tab. Example: `Orders waiting for payment`.
      - `tabView` (string) — How this status's tab displays its data: `table` = a plain table, `kanban` = a board whose columns are statuses (this status is the board's first column, followed by every status whose `kanbanParentStatusId` is this status ID). Absent on statuses that have no tab of their own: those carrying `kanbanParentStatusId` and, rarely, a status that is on no board either. Treat the value as an open vocabulary: further display types may be added. Example: `kanban`.
      - `kanbanParentStatusId` (integer) — Only on a status that is a column of another status's kanban board (absent otherwise). Such a status has NO tab of its own — the user reaches it only as a column of the board given by this ID, and moving a card between columns changes the record's status. Example: `42`.
      - `kanbanColumnName` (string) — Only on statuses that belong to a kanban board — either the board itself or one of its columns (absent otherwise). The label the user sees on that board column; falls back to `name` when no separate column label is configured. Example: `Done`.
    - `columns` (array of object) — Column structure for this table. Omitted when `verbose=false`.
      - `id` (integer) — Unique column ID Example: `1`.
      - `name` (string) — Column name Example: `Column 1`.
      - `hint` (string) — Present only when the column has a hint (absent otherwise). The help text people see on the column header — what the column means and what belongs in it, written by whoever set up the section. Example: `Kolik kusů dílu jde do jednoho obalu.`.
      - `possibleValues` (object, nullable) — Only on selection columns: the allowed options as a map of option id → option name; the value written to the column is the id. Null while a selection column has no options yet, and always null for other types, including `from_other_table` — a link column has no option list; its permitted values are row ids of the section given by `linkedTableId`. Example: `{"125":"Option A","126":"Option B"}`.
        - each value (string)
      - `linkedTableId` (integer, nullable) — Only on `from_other_table` columns (absent on all other types). ID of the section this column links to — accepted values are row ids from that section. Null while the link has not been configured yet. Example: `1494`.
      - `linkedColumnId` (integer, nullable) — Only on `from_other_table` columns (absent on all other types). ID of the column from the linked section that is displayed as the value. Null while it has not been configured yet. Example: `7974`.
      - `editable` (boolean) — Whether values for this column can be written via insert-table-row / update-table-row. False for auto-filled columns (formulas, sums, paired non-editable, link-driven date fills, …) and for columns the current key has no write permission on. Example: `true`.
      - `notEditableReason` (string) — Present only when `editable` is false (absent otherwise). Why the column cannot be written. The first values describe the COLUMN — the section computes or reserves the value, so no key can ever write it and the value must be produced by changing the columns it is derived from. `columnTypeIsNeverWritableByApi` = the system fills the column itself (who created the record, when, the status change time, the record ID) or it is an image uploaded in the app; no setting changes that. The last two describe THE CALLER — `callerHasNoEditPermissionForThisColumn` and `columnIsOutsideTheApiKeyWriteScope` — so the same column may be writable for a different user or key. One of: `valueTakenFromLinkedRecord`, `filledByAutomaticSeries`, `composedFromOtherColumns`, `filledBySumFromLinkedSection`, `filledByFormula`, `filledByDateDifference`, `filledByDateFromLinkedRows`, `columnTypeIsNeverWritableByApi`, `writingThroughApiDisabledForThisColumn`, `callerHasNoEditPermissionForThisColumn`, `columnIsOutsideTheApiKeyWriteScope`. Example: `filledByFormula`.
      - `type` (string) — Type of this column. `text` columns store HTML — see https://client.froggate.cloud/apidoc/text-column-html-format.md for the allowed tag/attribute list when writing values. `from_other_table` is a link to another section — see `linkedTableId`. Auto-filled columns are reported by the kind of value they hold: who created the record = `user` (read like any user column), creation and status-change time = `datetime`. One of: `varchar`, `text`, `float`, `date`, `datetime`, `selection`, `user`, `from_other_table`, `int`, `image`.
      - `valueFormat` (string) — JSON value format expected by `insert-table-row` / `update-table-row` for this column. `string` = JSON string. `number` = JSON number (int or float, no quotes). `integer` = JSON integer (used for selection option ids, user ids, link-target row ids). `date` = JSON string in YYYY-MM-DD format. `datetime` = JSON string in YYYY-MM-DD HH:MM:SS format. `object` = image columns only: read-only, a read returns `{fileName, size, width, height}` or null. One of: `string`, `number`, `integer`, `date`, `datetime`, `object`.
    - `linkedFrom` (array of object) — Present only when other sections link to this one (absent otherwise, and when `verbose=false`). Each item is a `from_other_table` column of another section whose `linkedTableId` is this section — listed only when that section's own `columns` would list the column to you. Records about this section's records kept in such a section are read there: `get-table-rows` on that section can filter by this section's columns through its link column. This section's rows that have or lack such a record are read with the filter condition `linkedFrom` / `notLinkedFrom` on that link column.
      - `tableId` (integer) — ID of the section that links to this one. Example: `1495`.
      - `tableName` (string, nullable) — Name of that section (its menu item name, as `mainMenuName` of its own entry). Example: `Complaints`.
      - `columnId` (integer) — ID of the link column in that section. Example: `7980`.
      - `columnName` (string) — Name of the link column. Example: `Shipment`.
    - `actions` (array of object) — Actions of this table that your API key may execute via `run-action`. Empty for most keys — an action appears here only when it is API-enabled and granted to your key. Omitted when `verbose=false`.
      - `actionId` (integer) — Action ID to pass to `run-action`. Example: `123`.
      - `name` (string) — Action name as configured in the section. Example: `Print labels`.
      - `resultType` (string) — What `run-action` returns for this action: `file` = a base64-encoded file, `message` = a text result. One of: `file`, `message`.
      - `fileType` (string, nullable) — File extension of the generated file. Null for `message` actions. Example: `pdf`.
      - `acceptsCount` (boolean) — Whether the action accepts the `count` parameter (e.g. number of labels per row).
      - `maxRows` (integer) — Maximum number of row ids in one `run-action` call for this action. Example: `500`.
      - `maxCount` (integer) — Maximum value of `count`. Present only when `acceptsCount` is true. Example: `500`.
      - `maxTotalItems` (integer) — Maximum of rows × count in one call. Present only when `acceptsCount` is true. Example: `2000`.
      - `allowedStatusIds` (array of integer, nullable) — Statuses in which rows may be processed by this action. Null = every status your key sees on this table.

#### 400 — Error response

Content type `application/json`:

- `status` (string) — Example: `error`.
- `statusInfo` (string) — Example: `API key is invalid for this company`.
- `errorCode` (string) — One of: `BAD_REQUEST`.
- `data` (null)


## POST /dynamic-tables/insert-table-row

**Insert table row**

Add new row to selected table.

### Request body (`application/json`)

- `tableId` (integer, format int64, required) — Example: `25`.
- `statusId` (integer, required) — Example: `15`.
- `columnsData` (array of object, required) — If the same columnId is listed more than once, only its last occurrence is used — for the stored value as well as for updateOnDuplicateColumnId.
  - `columnId` (integer) — Example: `110`.
  - `value` (one of the variants below) — Value to write. JSON type depends on the column's `valueFormat` from get-active-tables: string for text/date (YYYY-MM-DD)/datetime (YYYY-MM-DD HH:MM:SS), number for float (no quotes), integer for selection (option id) / user (user id) / link columns (target row id; a string of digits is accepted too, surrounding spaces ignored, any other value is refused). A date-and-time without a time zone is taken as Czech local time (Europe/Prague); one with a zone — `Z` or ±HH:MM, e.g. `2026-11-15T13:30:00Z`, also the form row reads return — is converted to it. Length limits for string columns: `varchar` up to 200 characters (longer values are silently truncated), `text` up to 1 MB of stored HTML (a longer value is refused with an error and nothing is written). Values written to `text` columns are interpreted as HTML and sanitized server-side — see https://client.froggate.cloud/apidoc/text-column-html-format.md for the allowed tag/attribute list and required patterns.
    - variant 1: string — Example: `test 123`.
    - variant 2: number — Example: `42.5`.
    - variant 3: integer — Example: `7`.
    - variant 4: null
- `updateOnDuplicateColumnId` (one of the variants below) — A column from columnsData, or a list of them, identifying an existing row. When a row of the table holds the same values in all of them, that row is updated with the other columns (or left as it is, see onDuplicate) instead of inserting a new one; when none does, a new row is inserted. Use a list when no single column tells the records apart, e.g. a date, a customer and a product together. A dropdown column is matched by the option id sent, a link by the linked row id. Every id must be a column of the table given in tableId, otherwise the request is rejected. When a listed column is missing from columnsData or its value is empty, the parameter is ignored and a new row is inserted — an empty value never matches an existing row.
  - variant 1: integer — Example: `110`.
  - variant 2: array of integer — Min items `1`.
- `onDuplicate` (string) — What happens to the row updateOnDuplicateColumnId finds: `update` writes the columns sent into it; `skip` leaves it as it is — nothing is written and no file is attached — and the answer returns its rowId with `duplicate: "skipped"`. Use `skip` to insert each record only once when the same data may be sent again. When onDuplicate is left out, the row found is updated. Send it only together with updateOnDuplicateColumnId; without it the request is rejected. One of: `update`, `skip`.
- `files` (array of object)
  - `fileName` (string) — Example: `test.jpg`.
  - `base64file` (string, format byte) — Example: `JVBERi0xLjQKJdPr6eEKMSAwIG9iago8PC9UaXRsZSAodGVzdCkKL1Byb2R1…`.
  - `note` (string) — Example: `test`.
  - `fileCategoryId` (integer, nullable) — Optional. Files the attachment into one of the section's file categories. The category must belong to the same section, otherwise the request is refused. Omit it or send null to leave the file uncategorised. The ids are listed in the app under Settings -> API -> Element IDs. Example: `4`.

### Responses

#### 200 — OK response

Content type `application/json`:

- `status` (string) — Example: `ok`.
- `statusInfo` (string)
- `errorCode` (string) — On error: `NOT_FOUND` — the table, status, column, file category or `updateOnDuplicateColumnId` does not exist in this table; `statusInfo` names which. Read the current IDs from `get-active-tables`. Scope refusals (table or column outside the key's access) come back as HTTP 403 — see Errors in the introduction.
- `data` (object)
  - `rowId` (integer) — Unique row ID Example: `1`.
  - `files` (array of object) — Uploaded files
    - `fileName` (string) — Example: `test.jpg`.
    - `fileId` (integer) — Unique file ID Example: `10`.
    - `fileCategoryId` (integer, nullable) — File category the file is filed under after the call; null when it has none. Re-sending a file that is already attached to the record returns that file, so this reports its resulting category rather than what was requested. Example: `4`.
  - `duplicate` (string) — Present only when updateOnDuplicateColumnId found an existing row: `updated` — the columns sent were written into it; `skipped` — it was left as it is (onDuplicate `skip`), rowId is that row and nothing was written. Absent when a new row was inserted. One of: `updated`, `skipped`.
  - `updatedColumns` (object) — Empty unless updateOnDuplicateColumnId matched a row and changed it: then, of the columns sent (and the status), those whose stored value the call changed. A column sent with the value it already holds is not listed; a column the section recomputes on its own is never listed, nor is one an API key uses as its password or access token column. Both values are the stored ones, in the column's own type (string, number or null) — date and date-time values in ISO 8601 (e.g. 2026-09-30T17:00:09+02:00).
    - `123` (object) — ID of affected column
      - `originalValue` (any) — Stored value before update — a string, number or null, by the column's type Example: `123`.
      - `newValue` (any) — Stored value after update — a string, number or null, by the column's type; may differ in form from the value sent (e.g. a date-time sent without seconds is stored with :00) Example: `456`.

#### 400 — Error response

Content type `application/json`:

- `status` (string) — Example: `error`.
- `statusInfo` (string) — Example: `API key is invalid for this company`.
- `errorCode` (string) — One of: `BAD_REQUEST`.
- `data` (null)


## POST /dynamic-tables/insert-table-rows

**Insert many table rows**

Writes up to 100 rows of one table in one request — for imports and synchronisations that would otherwise send `insert-table-row` once per record. Each row is written exactly as `insert-table-row` would write it: the same checks, the same upsert through `updateOnDuplicateColumnId`, the same automations that run after a row is written.

**Every row gets its own result.** Rows are written one after another in the order sent, and a refused or failed row does not stop the others. The request answers `status: "ok"` once every row has a result — even when some or all rows failed — and `data.rows` holds one result per row, in the order of `rows`. Read each row's `status` and re-send only the rows marked `error`, after fixing what their `errorCode` names.

The request is refused as a whole only when nothing can be written: a missing or malformed `tableId` or `rows`, no rows or more than 100, a table that does not exist, or a key that may not write into it. Then no row is written.

**Retrying safely.** When the request fails without an answer (a timeout, a lost connection), some rows may already be written. Give every row an `updateOnDuplicateColumnId` naming a column (or a list of columns) whose values are unique to the record, and sending the same rows again updates them instead of adding duplicates. A row answered with `INTERNAL_SERVER_ERROR` may or may not have been written; re-send it the same way.

Rows are written one after another, each running the same automations as `insert-table-row`, so a request of 100 rows into a table with many of them can take tens of seconds; allow for that in the client's timeout. Not available for public keys and login-flow keys (per-user frontend integrations), which write one row per request with `insert-table-row`.

### Request body (`application/json`)

- `tableId` (integer, format int64, required) — The table every row is written into. One request carries the rows of one table. Example: `25`.
- `rows` (array of object, required) — 1 to 100 rows, written in this order. Each row is the body of `insert-table-row` without `tableId` (a `tableId` equal to the request's is accepted, a different one refuses that row) and without `files` — attach files with `insert-table-row`, a row carrying them is refused. Each row is checked on its own, exactly like `insert-table-row` checks its body. Min items `1`, max items `100`.
  - `statusId` (integer, required) — Example: `15`.
  - `columnsData` (array of object, required) — If the same columnId is listed more than once, only its last occurrence is used — for the stored value as well as for updateOnDuplicateColumnId.
    - `columnId` (integer) — Example: `110`.
    - `value` (one of the variants below) — Value to write. JSON type depends on the column's `valueFormat` from get-active-tables: string for text/date (YYYY-MM-DD)/datetime (YYYY-MM-DD HH:MM:SS), number for float (no quotes), integer for selection (option id) / user (user id) / link columns (target row id; a string of digits is accepted too, surrounding spaces ignored, any other value is refused). A date-and-time without a time zone is taken as Czech local time (Europe/Prague); one with a zone — `Z` or ±HH:MM, e.g. `2026-11-15T13:30:00Z`, also the form row reads return — is converted to it. Length limits for string columns: `varchar` up to 200 characters (longer values are silently truncated), `text` up to 1 MB of stored HTML (a longer value is refused with an error and nothing is written). Values written to `text` columns are interpreted as HTML and sanitized server-side — see https://client.froggate.cloud/apidoc/text-column-html-format.md for the allowed tag/attribute list and required patterns.
      - variant 1: string — Example: `test 123`.
      - variant 2: number — Example: `42.5`.
      - variant 3: integer — Example: `7`.
      - variant 4: null
  - `updateOnDuplicateColumnId` (one of the variants below) — As in `insert-table-row`: when a row of the table already holds the values of this column (or of all the listed columns), that row is updated instead of inserting a new one. Rows are written one after another, so two rows of one request with the same values end as one record carrying the later row's values (the first row's with onDuplicate `skip`).
    - variant 1: integer — Example: `110`.
    - variant 2: array of integer — Min items `1`.
  - `onDuplicate` (string) — As in `insert-table-row`: `skip` leaves the row updateOnDuplicateColumnId finds as it is and writes nothing; with it, two rows of one request with the same values end as one record carrying the first row's values. One of: `update`, `skip`.

### Responses

#### 200 — OK response — every row has a result in `data.rows`; check each row's `status`. A refusal of the whole request comes back as `status: "error"` with `data: null`.

Content type `application/json`:

- `status` (string) — Example: `ok`.
- `statusInfo` (string) — Example: `Rows processed: 1 written, 1 failed`.
- `errorCode` (string, nullable) — Only when the whole request is refused: `MISSING_PARAMETER` — `tableId` or `rows` is missing; `INVALID_PARAMETER` — `tableId` is not an integer, or `rows` is not an array, is empty or has more than 100 rows; `NOT_FOUND` — the table does not exist. No row is written in any of these cases. Example: `null`.
- `data` (object, nullable)
  - `batchId` (string) — Identifies this request. Each row is listed in Settings → API → Log as a record of its own, and this value finds all of them there; quote it when reporting a problem. Example: `3f9c2a71d04be855`.
  - `okCount` (integer) — Rows without an error: written, or left as they were by onDuplicate `skip` (counted in `skippedCount`). Example: `1`.
  - `skippedCount` (integer) — Of the `okCount` rows, those onDuplicate `skip` left as they were; nothing was written into them. The rows written are `okCount - skippedCount`. When it is not 0, `statusInfo` names them too, e.g. "Rows processed: 1 written, 1 left as they were, 0 failed". Example: `0`.
  - `errorCount` (integer) — Rows refused or failed. Example: `1`.
  - `rows` (array of object) — One result per row, in the order of the request's `rows`.
    - `index` (integer) — Position of the row in the request's `rows`, counted from 0. Example: `0`.
    - `status` (string) — One of: `ok`, `error`.
    - `statusInfo` (string) — On success "Row inserted" (also when an upsert updated an existing row), or that nothing was written when onDuplicate `skip` left an existing row; on error the reason, naming the column or value it concerns. Example: `Row inserted`.
    - `errorCode` (string, nullable) — On error: `NOT_FOUND` — the status, a column or `updateOnDuplicateColumnId` does not exist in this table; `MISSING_PARAMETER` — the row lacks `statusId`, `columnsData` or a column's `columnId` / `value`; `INVALID_PARAMETER` — a value of the wrong type, a selection option, linked row or user that does not exist, a column that cannot be written, an `updateOnDuplicateColumnId` that is neither a column id nor a list of them, an `onDuplicate` other than `update` or `skip`, `onDuplicate` without `updateOnDuplicateColumnId`, a row that is not an object, carries a `tableId` other than the request's integer `tableId`, or carries `files`; `BAD_REQUEST` — the row is outside the key's scope (a column or status the key may not write, a status change it may not make), which `insert-table-row` answers with HTTP 403; `INTERNAL_SERVER_ERROR` — a failure on our side, `statusInfo` carries a reference to quote. Example: `null`.
    - `rowId` (integer, nullable) — ID of the row written — a new one, or the existing row an upsert updated or left as it is. `null` on error. Example: `123`.
    - `duplicate` (string) — As in `insert-table-row`: present only when `updateOnDuplicateColumnId` found an existing row — `updated`, or `skipped` when onDuplicate `skip` left it as it is. One of: `updated`, `skipped`.
    - `updatedColumns` (object, nullable) — As in `insert-table-row`: empty unless `updateOnDuplicateColumnId` matched a row and changed it; then, of the columns sent (and the status), those whose stored value the row changed, each with `originalValue` and `newValue`. `null` on error.

#### 400 — Error response

Content type `application/json`:

- `status` (string) — Example: `error`.
- `statusInfo` (string) — Example: `API key is invalid for this company`.
- `errorCode` (string) — One of: `BAD_REQUEST`.
- `data` (null)

#### 403 — The key may not use this endpoint (public and login-flow keys), or may not write into the table. No row is written.

Content type `application/json`:

- `status` (string) — Example: `error`.
- `statusInfo` (string)
- `errorCode` (string) — One of: `BAD_REQUEST`.
- `data` (null)


## POST /dynamic-tables/update-table-row

**Update table row**

Update row in selected table. To delete a row, set `statusId` to `0` — there is no separate delete endpoint, this is the system-wide soft-delete convention.

### Request body (`application/json`)

- `tableId` (integer, format int64, required) — Example: `25`.
- `rowId` (integer, required) — Example: `1`.
- `update` (object, required)
  - `columnsData` (array of object)
    - `columnId` (integer) — Example: `110`.
    - `value` (one of the variants below) — Value to write. JSON type depends on the column's `valueFormat` from get-active-tables: string for text/date (YYYY-MM-DD)/datetime (YYYY-MM-DD HH:MM:SS), number for float (no quotes), integer for selection (option id) / user (user id) / link columns (target row id; a string of digits is accepted too, surrounding spaces ignored, any other value is refused). A date-and-time without a time zone is taken as Czech local time (Europe/Prague); one with a zone — `Z` or ±HH:MM, e.g. `2026-11-15T13:30:00Z`, also the form row reads return — is converted to it. Length limits for string columns: `varchar` up to 200 characters (longer values are silently truncated), `text` up to 1 MB of stored HTML (a longer value is refused with an error and nothing is written). Values written to `text` columns are interpreted as HTML and sanitized server-side — see https://client.froggate.cloud/apidoc/text-column-html-format.md for the allowed tag/attribute list and required patterns.
      - variant 1: string — Example: `test 123`.
      - variant 2: number — Example: `42.5`.
      - variant 3: integer — Example: `7`.
      - variant 4: null
  - `statusId` (integer) — Example: `10`.
  - `insertFiles` (array of object)
    - `fileName` (string) — Example: `test.jpg`.
    - `base64file` (string, format byte) — Example: `JVBERi0xLjQKJdPr6eEKMSAwIG9iago8PC9UaXRsZSAodGVzdCkKL1Byb2R1…`.
    - `note` (string) — Example: `test`.
    - `fileCategoryId` (integer, nullable) — Optional. Files the attachment into one of the section's file categories. The category must belong to the same section, otherwise the request is refused. Omit it or send null to leave the file uncategorised. The ids are listed in the app under Settings -> API -> Element IDs. Example: `4`.
  - `updateFiles` (array of object) — Refiles files already attached to this row into a different file category. The file content is not touched.
    - `fileId` (integer, required) — Id of a file already attached to this row. A file of another row, or one the key's user may not open in the app, is refused. Example: `10`.
    - `fileCategoryId` (integer, nullable, required) — The section's file category to file it under, or null to leave it uncategorised. The category must belong to the same section. The ids are listed in the app under Settings -> API -> Element IDs. Example: `4`.

### Responses

#### 200 — OK response

Content type `application/json`:

- `status` (string) — Example: `ok`.
- `statusInfo` (string)
- `errorCode` (string) — On error: `NOT_FOUND` — the table, row, status, column, file category or file does not exist; `statusInfo` names which. Read the current IDs from `get-active-tables`. Scope refusals (table, column, status or row outside the key's access) come back as HTTP 403 — see Errors in the introduction.
- `data` (object)
  - `files` (array of object) — Uploaded files
    - `fileName` (string) — Example: `test.jpg`.
    - `fileId` (integer) — Unique file ID Example: `10`.
    - `fileCategoryId` (integer, nullable) — File category the file is filed under after the call; null when it has none. Re-sending a file that is already attached to the record returns that file, so this reports its resulting category rather than what was requested. Example: `4`.
  - `updatedFiles` (array of object) — Files refiled by updateFiles
    - `fileId` (integer) — Unique file ID Example: `10`.
    - `fileCategoryId` (integer, nullable) — File category the file is now filed under Example: `4`.
  - `updatedColumns` (object) — Of the columns sent (and the status), those whose stored value this call changed. A column sent with the value it already holds is not listed; a column the section recomputes on its own is never listed, nor is one an API key uses as its password or access token column. Both values are the stored ones, in the column's own type (string, number or null) — date and date-time values in ISO 8601 (e.g. 2026-09-30T17:00:09+02:00).
    - `123` (object) — ID of affected column
      - `originalValue` (any) — Stored value before update — a string, number or null, by the column's type Example: `123`.
      - `newValue` (any) — Stored value after update — a string, number or null, by the column's type; may differ in form from the value sent (e.g. a date-time sent without seconds is stored with :00) Example: `456`.

#### 400 — Error response

Content type `application/json`:

- `status` (string) — Example: `error`.
- `statusInfo` (string) — Example: `API key is invalid for this company`.
- `errorCode` (string) — One of: `BAD_REQUEST`.
- `data` (null)


## POST /dynamic-tables/update-rows-by-filter

**Update rows by filter**

Changes every row of a table that a filter selects, by one rule: each changed column gets a fixed value or the value of another column of the same row, optionally only where it is empty, and the rows may move to another status. Use it instead of many `update-table-row` calls when the same change goes to many rows; a value that differs per row is `update-table-row`'s. It never deletes.

**Start:** send the filter, the changes and `expectedRows` — the number of rows the update is to change (with a change only into empty cells, or a status change, only the rows that would change count). When the filter selects another number, nothing is written and the answer is `ROW_COUNT_MISMATCH` with the right number in `data.rowCount`.

**In parts:** each call works about 20 seconds and answers how many rows are done and remain. While `done` is `false`, call again with only the returned `operationId` — nothing runs between the calls, so an update you stop calling stays half done. An `operationId` lasts an hour from its last call and only for the key that started it. Set your client's timeout well above 20 seconds and send the parts one after another, never two at once (`OPERATION_RUNNING`).

**Which rows:** those the filter selected when the update started — rows added later are not changed; a row the filter no longer selects when its turn comes is skipped (`skippedRows`). Each row is written as by `update-table-row`, with the same checks of the key and the section's automations; a refused row is counted in `failures` with its reason and the rest go on.

**Which keys:** a backend key and the temporary key an application receives inside a FROGGATE section (`fgs_temp_…`). A public key and a login-flow (signed-in user) key get HTTP 403. At most 50000 rows and 20 changed columns.

### Request body (`application/json`)

- `tableId` (integer, format int64) — Example: `25`.
- `filter` (object) — The same filter as in `get-table-rows` (`status`, `id`, `columnsValues`, `columnsNotNull`, `conditions`) — the update changes exactly the rows `get-table-rows` would return with it.
  - `status` (one of the variants below) — ID of a status, or a list of status IDs, as in `get-table-rows`. Example: `15`.
    - variant 1: integer
    - variant 2: array of integer
  - `columnsValues` (object) — Exact match on column values, as in `get-table-rows`.
  - `columnsNotNull` (array of integer) — Column IDs that must be non-empty.
  - `conditions` (array of object) — Max items `50`.
    - `columnId` (integer) — Column ID — of this table, or of a table this one links to (joined the same way as in `columnsValues`); for `linkedFrom` / `notLinkedFrom` the link column of a table that links to this one. Only a column the API key can read; any other is refused with an error naming it. A condition has `columnId` or `columnIds`, not both. Example: `123`.
    - `columnIds` (array of integer) — Instead of `columnId`: several columns checked by one condition, each as `columnId` would be. A row matches when the condition holds in at least one of them — `{"columnIds": [123, 124, 125], "operator": "contains", "value": "novak"}` finds `novak` in the name, the e-mail or the phone. With `neq`, `notIn` and `notContains` a row matches when it holds in all of them, so none of the columns holds the value. Not with `linkedFrom` / `notLinkedFrom`. Max items `20`.
    - `valueColumnId` (integer) — Instead of `value`: the column of the same row the cell is compared with, for `eq`, `neq`, `gt`, `gte`, `lt` and `lte` — orders finished after their deadline are `{"columnId": 129, "operator": "gt", "valueColumnId": 130}`. Two columns compare when they hold the same kind of value: numbers; dates and dates with time, where a date against a date with time compares days (finished at any time on the deadline day is not after it); and with `eq` / `neq` only, short texts, users (who-added included), links to the same table, or selections (by option name). Any other pair, a long text, or a column compared with itself is refused with `INVALID_PARAMETER`. An empty cell on either side matches no comparison except `neq`, which matches every row `eq` does not. Example: `130`.
    - `operator` (string, required) — - `eq` / `neq` — equal / not equal. `neq` also matches empty cells. - `gt`, `gte`, `lt`, `lte` — greater than, greater or equal, less than, less or equal. - `between` — `value` is `[from, to]`, both included. On a number or a date `from` after `to` is refused with `INVALID_PARAMETER`, not answered with an empty result. - `in` / `notIn` — `value` is a list (at most 1000 values). `notIn` also matches empty cells. On a text column the whole text must equal a value; to find a value inside a longer text, use `contains`. - `contains` — the text contains `value`, ignoring case and diacritics (`dvorak` finds `Dvořák`, `DVOŘÁK` finds `dvorak`). `value` may also be a list of texts (at most 1000): a row matches when its text contains any of them. A whole number in the list is searched for as its digits. - `notContains` — the text contains none of the texts in `value` (a text or a list, as for `contains`). Like `neq`, it also matches empty cells. - `empty` / `notEmpty` — the cell is empty / filled; no `value`. On a text column an empty text counts as empty. - `linkedFrom` / `notLinkedFrom` — the row has / has no record in another table that points to it: `columnId` is that table's link column to this table (listed under `linkedFrom` of this table in `get-active-tables`), no `value`. `conditions` and `status` narrow which of its records count, for example customers without an order this year: `{"columnId": 7458, "operator": "notLinkedFrom", "conditions": [{"columnId": 7460, "operator": "gte", "value": "2026-01-01"}]}`. Only records in the statuses the API key may read in that table count — never a deleted record. That table must be readable to the key as a whole (for a signed-in user only a shared table), and its columns used here readable too; any other column is refused with an error naming it. `contains` and `notContains` with `wholeWord: true` match each text only as whole words: `Pro` finds `Kit-Pro` and `(Pro)`, not `Profil`. Anything that is not a letter or a digit separates words, a text of several words is found with the words in that order, and a long-text column is read without its HTML. `null` in the list of `in`, `notIn`, `contains` or `notContains` stands for an empty cell: `{"operator": "contains", "value": ["test", null]}` finds the cells containing `test` and the empty ones, `{"operator": "notContains", "value": ["test", null]}` the filled cells not containing it. A list of only `null` is the same as `empty` (`in`, `contains`) or `notEmpty` (`notIn`, `notContains`). Which operators a column takes depends on its type: a number, a date and a text take all of them except that `contains` and `notContains` are for texts only; a date and time takes `eq`, `neq`, the ranges and `between`, `empty` and `notEmpty`; a selection, a user, a who-added and a link column take `eq`, `neq`, `in`, `notIn`, `contains`, `notContains`, `empty` and `notEmpty` — `contains` and `notContains` search what the column shows (an option's name, a user's name, the text a link shows), the others compare as described at `value` unless `compareBy` says otherwise; any other column only `empty` and `notEmpty`. A link whose `valueDisplay` is no text (its displayed column holds a number or a date, or a read returns none) refuses `contains` / `notContains` with `INVALID_PARAMETER`. A list of values to find (`in`, or `contains` with a list) is answered by `get-table-rows` with `parameters.unmatchedValues`: the values that no row matching the whole filter equals (`in`) or contains (`contains`), across all pages; a `null` of the list is never listed there. One of: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `between`, `in`, `notIn`, `contains`, `notContains`, `empty`, `notEmpty`, `linkedFrom`, `notLinkedFrom`. Example: `between`.
    - `value` (one of the variants below) — The value to compare with — omitted (or null) for `empty` / `notEmpty`, for `linkedFrom` / `notLinkedFrom` and with `valueColumnId`, a list of two for `between`, a list for `in` / `notIn`, a text or a list of texts for `contains` / `notContains`; `null` in the list of these four stands for an empty cell. A number column takes numbers; a date column a date `YYYY-MM-DD`; a date-and-time column `YYYY-MM-DD HH:MM:SS` or a bare date `YYYY-MM-DD`, which stands for the whole day (`lte 2026-09-30` includes that evening, `eq 2026-09-30` matches any time on that day); a selection column option IDs (as in `get-active-tables` → `possibleValues`; a number or the same digits as text) or option names, and a value that is neither an option ID nor an option name of the column is refused; a user or who-added column user IDs; a link column IDs of rows in the linked table; with `compareBy: "display"` these three take what they show instead (see `compareBy`), and `contains` / `notContains` always a text searched in what they show; a text column a text. Example: `["2026-07-01","2026-09-30"]`.
      - variant 1: string, nullable
      - variant 2: number
      - variant 3: array of one of the variants below
        - variant 1: string, nullable
        - variant 2: number
    - `compareBy` (string) — What a link, selection, user or who-added column is compared by. Left out (or `null`), the condition compares as it always has: a link and a user column by ID, a selection by option ID or option name. - `display` — what the column shows, the same as a read returns: for a link its `valueDisplay` (the linked row's value in the column the link displays), compared with the operators of that column, so a text takes `eq`, `in`, `contains`…, a number or a date also the ranges; for a selection the option name only, so a name made of digits is never taken for an option ID; for a user or who-added column the user's name (`eq` / `in` the whole name, `contains` a part of it; one name may be several users). `{"columnId": 126, "operator": "in", "value": ["Jan Novák", "Petr Dvořák"], "compareBy": "display"}` finds the rows linking to either of them; `{"columnId": 127, "operator": "eq", "value": 2024001, "compareBy": "display"}` the row linking to the order the link shows as `2024001`, whatever that order's ID. - `id` — IDs only: a link's linked row IDs, a selection's option IDs (a name is refused), a user's ID. Not with `contains` / `notContains`, which search text. On any other column `display` changes nothing (it shows what it stores) and `id` is refused with `INVALID_PARAMETER`. A link that shows nothing a read returns, or a value that is no text, number or date, refuses `display`; inside `linkedFrom` so does a link of the linking table to itself. A user or who-added column with `compareBy: "display"` takes a `value`, not a `valueColumnId`. Not on `linkedFrom` / `notLinkedFrom` itself, only on the conditions inside it. One of: `id`, `display`. Example: `display`.
    - `wholeWord` (boolean) — `true` matches each text of `contains` / `notContains` only as whole words, as described at `operator`; with any other operator `true` is refused with `INVALID_PARAMETER`. The whole-word conditions of one read check at most 100 texts times columns together (for example 25 texts in 4 columns), the conditions inside `linkedFrom` included, since each such check costs far more than a plain `contains`; more is refused with `INVALID_PARAMETER`. Default `false` (`null` means the same), which every operator takes. Example: `true`.
    - `conditions` (array of object) — Only with `linkedFrom` / `notLinkedFrom` (anywhere else refused with `INVALID_PARAMETER`): conditions on the records of the linking table, on its own columns, in the same shape as a condition here except that they cannot be `linkedFrom` / `notLinkedFrom`. A record counts when it matches all of them. Max items `50`.
      - `columnId` (integer) — Example: `7460`.
      - `columnIds` (array of integer) — As `columnIds` above, with columns of the linking table. Max items `20`.
      - `operator` (string, required) — One of: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `between`, `in`, `notIn`, `contains`, `notContains`, `empty`, `notEmpty`.
      - `value` (any) — As `value` above.
      - `valueColumnId` (integer) — As `valueColumnId` above, a column of the linking table.
      - `wholeWord` (boolean) — As `wholeWord` above.
      - `compareBy` (string) — As `compareBy` above. One of: `id`, `display`.
    - `status` (one of the variants below) — Only with `linkedFrom` / `notLinkedFrom` (anywhere else refused with `INVALID_PARAMETER`): status ID(s) of the linking table; its records in other statuses do not count. A status the key cannot read there is refused with `INVALID_PARAMETER`. Example: `[12,13]`.
      - variant 1: integer
      - variant 2: array of integer
- `changes` (array of object) — The changed columns. Each has `columnId` and exactly one of `value` (a fixed value in the column's format, as in `update-table-row`; `null` empties the cell) and `fromColumnId` (the value of another column of the same row). A copy takes a column of the same type; a text column takes text, numbers, dates and options, a number column a row ID, a date column a date and time. Max items `20`.
  - `columnId` (integer, required) — Example: `123`.
  - `value` (any) — Fixed value for every row. Example: `Shipped`.
  - `fromColumnId` (integer) — Column of the same row whose value is copied. Example: `124`.
  - `onlyEmpty` (boolean) — Change the cell only where it is empty. Default: `false`.
- `statusId` (integer) — Status to move the rows to; omit to keep theirs. `0` (delete) is refused — this endpoint never deletes. Example: `16`.
- `expectedRows` (integer) — Required to start: how many rows the update is to change, as agreed with whoever asked for it. When the filter selects another number, nothing is written and the answer is `ROW_COUNT_MISMATCH` with the right number in `data.rowCount`. Example: `1200`.
- `operationId` (string) — The `operationId` of the previous answer: goes on with that update. Send nothing else.

### Responses

#### 200 — OK response

Content type `application/json`:

- `status` (string) — Example: `ok`.
- `statusInfo` (string)
- `errorCode` (string) — On error: `NOT_FOUND` — no active table with this `tableId`, a status or column that does not exist, or no running update with this `operationId` (it finished, an hour passed since its last call, or another key started it — start it again with the filter). `NOT_ALLOWED` — the API key's user has no access to the data of this table. `ROW_COUNT_MISMATCH` — the filter selects another number of rows than `expectedRows`; nothing was written, `data.rowCount` is the right number. `OPERATION_RUNNING` — another call of the same update has not answered yet; call again once it has. A table, column or status outside the key's write access comes back as HTTP 403 — see Errors in the introduction.
- `data` (object)
  - `operationId` (string, nullable) — Send it alone in the next call while `done` is false; null once the update is done.
  - `done` (boolean)
  - `totalRows` (integer) — Rows the update started with.
  - `processedRows` (integer)
  - `remainingRows` (integer)
  - `updatedRows` (integer) — Rows changed so far, over all the calls.
  - `unchangedRows` (integer) — Rows that already had the values (or got their cell filled meanwhile, with `onlyEmpty`).
  - `skippedRows` (integer) — Rows the filter no longer selected when their turn came.
  - `failedRows` (integer)
  - `failures` (array of object) — Refused rows by reason, with up to 20 of their IDs.
    - `reason` (string)
    - `count` (integer)
    - `rowIds` (array of integer)
  - `rowCount` (integer) — With `ROW_COUNT_MISMATCH` only: the number of rows the update would change.

#### 400 — Error response

Content type `application/json`:

- `status` (string) — Example: `error`.
- `statusInfo` (string) — Example: `API key is invalid for this company`.
- `errorCode` (string) — One of: `BAD_REQUEST`.
- `data` (null)


## POST /dynamic-tables/get-table-rows

**Get table rows**

Get data of selected table rows

### Request body (`application/json`)

- `tableId` (integer, format int64, required) — Example: `25`.
- `parameters` (object) — Main parameters for request
  - `limit` (integer) — Number of records per page. A larger value is refused with `INVALID_PARAMETER`; read more rows page by page. Minimum `1`, maximum `1000`. Default: `100`. Example: `10`.
  - `page` (integer) — Page number, starting at 1. The response's `parameters.pages` says how many pages there are at the requested `limit`. Minimum `1`. Default: `1`. Example: `1`.
  - `order` (string) — Order of records. With `orderBy` it is the direction of that column's values. Without it, records are ordered by the time they were added (`DESC` = newest first). They follow their manual order (records dragged into place) instead when `filter.status` asks for exactly one status whose tab is sorted manually — by its own setting, by the section's, or because it is shown as a kanban board (in the order of its cards) — or, without a filter for exactly one status, when the whole section is sorted manually. `DESC` then lists them top to bottom as the table shows them, `ASC` bottom to top. One of: `ASC`, `DESC`. Default: `DESC`. Example: `ASC`.
  - `orderBy` (integer) — ID of a column to order the records by its value, in the direction of `order`. Records with the same value come in the order of their ID, in the same direction, so pages neither overlap nor skip records. Empty cells come first with `ASC` and last with `DESC`. It takes a text, number, ID, date, date-and-time, time-added, status-change-time or selection column (a selection by the option's name); a user, "who added", link, long-text or image column is refused with `INVALID_PARAMETER`, and so is a column the API key cannot read. Example: `123`.
  - `returnColumns` (array of integer) — If set, each returned row's columns map contains only these column IDs. If omitted, every column the key can see is returned. Column IDs that are inaccessible or do not exist on the table are ignored.
- `filter` (object) — If this parameters is set, records are filtered by selected filters. All filters are applied. If you want to filter for example just by status - add only status parameter. Only columns the API key can read may be used in columnsValues, columnsNotNull and conditions; any other column is refused with an error naming it. A column of a linked section is usable when it is the display value (valueDisplay) of a link column the key reads, or when the key may read that section (for a signed-in user only a shared section). A column you can see in get-active-tables that belongs to a section this table does not link to is refused with INVALID_PARAMETER — when that section links to this one (`linkedFrom` in get-active-tables), put the condition inside a `linkedFrom` / `notLinkedFrom` condition on its link column. An empty list ([]) counts as no filter.
  - `status` (one of the variants below) — ID of a status, or a list of status IDs (rows in any of them). An empty list matches no row; an item that is not a whole number is refused with `INVALID_PARAMETER`. Example: `15`.
    - variant 1: integer
    - variant 2: array of integer
  - `id` (integer) — ID of row Example: `26`.
  - `columnsValues` (object) — If this parameters is set, rows are filtered by an exact match on column values. Each key is a column ID (surrounding spaces are ignored; a key made of anything else than digits is refused). A value matches rows where the column equals it: give a text column text, a selection column the option's name or ID, a number, user or link column a number (a boolean counts as 1 or 0) — a number given to a text column is compared as a number and matches the wrong rows; a date column a date YYYY-MM-DD, a date-and-time column a date (the whole day) or a date and time YYYY-MM-DD HH:MM:SS (the form a read returns, with T and a time zone, is accepted too) — any other value there is refused with INVALID_PARAMETER, except an empty text and a zero date (0000-00-00), which are not checked as a date and are compared as sent. A null value matches rows where the column is empty (IS NULL). All conditions are combined with AND.
    - `123` (string|number|boolean|null) — '123' is just example - it is ID of column. The row's value in this column must equal the given value, or be empty when the value is null. If this table is connected to another table, you can also use the column ID from the target table; only connected rows the API key can read count (rows in the statuses the key allows for that table, never deleted rows). Example: `test`.
    - `456` (string|number|boolean|null) — Example: `test`.
  - `columnsNotNull` (array of integer) — Column IDs that must be non-empty (IS NOT NULL). To match empty cells (IS NULL) instead, pass the column with a null value in columnsValues.
  - `conditions` (array of object) — Conditions with an operator — ranges (dates, numbers), lists, text search, empty / filled, and whether a record of another table points to the row (`linkedFrom` / `notLinkedFrom`). Use them where an exact match in `columnsValues` is not enough, for example rows of one month: `{"columnId": 123, "operator": "between", "value": ["2026-09-01", "2026-09-30"]}`. Max items `50`.
    - `columnId` (integer) — Column ID — of this table, or of a table this one links to (joined the same way as in `columnsValues`); for `linkedFrom` / `notLinkedFrom` the link column of a table that links to this one. Only a column the API key can read; any other is refused with an error naming it. A condition has `columnId` or `columnIds`, not both. Example: `123`.
    - `columnIds` (array of integer) — Instead of `columnId`: several columns checked by one condition, each as `columnId` would be. A row matches when the condition holds in at least one of them — `{"columnIds": [123, 124, 125], "operator": "contains", "value": "novak"}` finds `novak` in the name, the e-mail or the phone. With `neq`, `notIn` and `notContains` a row matches when it holds in all of them, so none of the columns holds the value. Not with `linkedFrom` / `notLinkedFrom`. Max items `20`.
    - `valueColumnId` (integer) — Instead of `value`: the column of the same row the cell is compared with, for `eq`, `neq`, `gt`, `gte`, `lt` and `lte` — orders finished after their deadline are `{"columnId": 129, "operator": "gt", "valueColumnId": 130}`. Two columns compare when they hold the same kind of value: numbers; dates and dates with time, where a date against a date with time compares days (finished at any time on the deadline day is not after it); and with `eq` / `neq` only, short texts, users (who-added included), links to the same table, or selections (by option name). Any other pair, a long text, or a column compared with itself is refused with `INVALID_PARAMETER`. An empty cell on either side matches no comparison except `neq`, which matches every row `eq` does not. Example: `130`.
    - `operator` (string, required) — - `eq` / `neq` — equal / not equal. `neq` also matches empty cells. - `gt`, `gte`, `lt`, `lte` — greater than, greater or equal, less than, less or equal. - `between` — `value` is `[from, to]`, both included. On a number or a date `from` after `to` is refused with `INVALID_PARAMETER`, not answered with an empty result. - `in` / `notIn` — `value` is a list (at most 1000 values). `notIn` also matches empty cells. On a text column the whole text must equal a value; to find a value inside a longer text, use `contains`. - `contains` — the text contains `value`, ignoring case and diacritics (`dvorak` finds `Dvořák`, `DVOŘÁK` finds `dvorak`). `value` may also be a list of texts (at most 1000): a row matches when its text contains any of them. A whole number in the list is searched for as its digits. - `notContains` — the text contains none of the texts in `value` (a text or a list, as for `contains`). Like `neq`, it also matches empty cells. - `empty` / `notEmpty` — the cell is empty / filled; no `value`. On a text column an empty text counts as empty. - `linkedFrom` / `notLinkedFrom` — the row has / has no record in another table that points to it: `columnId` is that table's link column to this table (listed under `linkedFrom` of this table in `get-active-tables`), no `value`. `conditions` and `status` narrow which of its records count, for example customers without an order this year: `{"columnId": 7458, "operator": "notLinkedFrom", "conditions": [{"columnId": 7460, "operator": "gte", "value": "2026-01-01"}]}`. Only records in the statuses the API key may read in that table count — never a deleted record. That table must be readable to the key as a whole (for a signed-in user only a shared table), and its columns used here readable too; any other column is refused with an error naming it. `contains` and `notContains` with `wholeWord: true` match each text only as whole words: `Pro` finds `Kit-Pro` and `(Pro)`, not `Profil`. Anything that is not a letter or a digit separates words, a text of several words is found with the words in that order, and a long-text column is read without its HTML. `null` in the list of `in`, `notIn`, `contains` or `notContains` stands for an empty cell: `{"operator": "contains", "value": ["test", null]}` finds the cells containing `test` and the empty ones, `{"operator": "notContains", "value": ["test", null]}` the filled cells not containing it. A list of only `null` is the same as `empty` (`in`, `contains`) or `notEmpty` (`notIn`, `notContains`). Which operators a column takes depends on its type: a number, a date and a text take all of them except that `contains` and `notContains` are for texts only; a date and time takes `eq`, `neq`, the ranges and `between`, `empty` and `notEmpty`; a selection, a user, a who-added and a link column take `eq`, `neq`, `in`, `notIn`, `contains`, `notContains`, `empty` and `notEmpty` — `contains` and `notContains` search what the column shows (an option's name, a user's name, the text a link shows), the others compare as described at `value` unless `compareBy` says otherwise; any other column only `empty` and `notEmpty`. A link whose `valueDisplay` is no text (its displayed column holds a number or a date, or a read returns none) refuses `contains` / `notContains` with `INVALID_PARAMETER`. A list of values to find (`in`, or `contains` with a list) is answered by `get-table-rows` with `parameters.unmatchedValues`: the values that no row matching the whole filter equals (`in`) or contains (`contains`), across all pages; a `null` of the list is never listed there. One of: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `between`, `in`, `notIn`, `contains`, `notContains`, `empty`, `notEmpty`, `linkedFrom`, `notLinkedFrom`. Example: `between`.
    - `value` (one of the variants below) — The value to compare with — omitted (or null) for `empty` / `notEmpty`, for `linkedFrom` / `notLinkedFrom` and with `valueColumnId`, a list of two for `between`, a list for `in` / `notIn`, a text or a list of texts for `contains` / `notContains`; `null` in the list of these four stands for an empty cell. A number column takes numbers; a date column a date `YYYY-MM-DD`; a date-and-time column `YYYY-MM-DD HH:MM:SS` or a bare date `YYYY-MM-DD`, which stands for the whole day (`lte 2026-09-30` includes that evening, `eq 2026-09-30` matches any time on that day); a selection column option IDs (as in `get-active-tables` → `possibleValues`; a number or the same digits as text) or option names, and a value that is neither an option ID nor an option name of the column is refused; a user or who-added column user IDs; a link column IDs of rows in the linked table; with `compareBy: "display"` these three take what they show instead (see `compareBy`), and `contains` / `notContains` always a text searched in what they show; a text column a text. Example: `["2026-07-01","2026-09-30"]`.
      - variant 1: string, nullable
      - variant 2: number
      - variant 3: array of one of the variants below
        - variant 1: string, nullable
        - variant 2: number
    - `compareBy` (string) — What a link, selection, user or who-added column is compared by. Left out (or `null`), the condition compares as it always has: a link and a user column by ID, a selection by option ID or option name. - `display` — what the column shows, the same as a read returns: for a link its `valueDisplay` (the linked row's value in the column the link displays), compared with the operators of that column, so a text takes `eq`, `in`, `contains`…, a number or a date also the ranges; for a selection the option name only, so a name made of digits is never taken for an option ID; for a user or who-added column the user's name (`eq` / `in` the whole name, `contains` a part of it; one name may be several users). `{"columnId": 126, "operator": "in", "value": ["Jan Novák", "Petr Dvořák"], "compareBy": "display"}` finds the rows linking to either of them; `{"columnId": 127, "operator": "eq", "value": 2024001, "compareBy": "display"}` the row linking to the order the link shows as `2024001`, whatever that order's ID. - `id` — IDs only: a link's linked row IDs, a selection's option IDs (a name is refused), a user's ID. Not with `contains` / `notContains`, which search text. On any other column `display` changes nothing (it shows what it stores) and `id` is refused with `INVALID_PARAMETER`. A link that shows nothing a read returns, or a value that is no text, number or date, refuses `display`; inside `linkedFrom` so does a link of the linking table to itself. A user or who-added column with `compareBy: "display"` takes a `value`, not a `valueColumnId`. Not on `linkedFrom` / `notLinkedFrom` itself, only on the conditions inside it. One of: `id`, `display`. Example: `display`.
    - `wholeWord` (boolean) — `true` matches each text of `contains` / `notContains` only as whole words, as described at `operator`; with any other operator `true` is refused with `INVALID_PARAMETER`. The whole-word conditions of one read check at most 100 texts times columns together (for example 25 texts in 4 columns), the conditions inside `linkedFrom` included, since each such check costs far more than a plain `contains`; more is refused with `INVALID_PARAMETER`. Default `false` (`null` means the same), which every operator takes. Example: `true`.
    - `conditions` (array of object) — Only with `linkedFrom` / `notLinkedFrom` (anywhere else refused with `INVALID_PARAMETER`): conditions on the records of the linking table, on its own columns, in the same shape as a condition here except that they cannot be `linkedFrom` / `notLinkedFrom`. A record counts when it matches all of them. Max items `50`.
      - `columnId` (integer) — Example: `7460`.
      - `columnIds` (array of integer) — As `columnIds` above, with columns of the linking table. Max items `20`.
      - `operator` (string, required) — One of: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `between`, `in`, `notIn`, `contains`, `notContains`, `empty`, `notEmpty`.
      - `value` (any) — As `value` above.
      - `valueColumnId` (integer) — As `valueColumnId` above, a column of the linking table.
      - `wholeWord` (boolean) — As `wholeWord` above.
      - `compareBy` (string) — As `compareBy` above. One of: `id`, `display`.
    - `status` (one of the variants below) — Only with `linkedFrom` / `notLinkedFrom` (anywhere else refused with `INVALID_PARAMETER`): status ID(s) of the linking table; its records in other statuses do not count. A status the key cannot read there is refused with `INVALID_PARAMETER`. Example: `[12,13]`.
      - variant 1: integer
      - variant 2: array of integer

### Responses

#### 200 — OK response

Content type `application/json`:

- `status` (string) — Example: `ok`.
- `statusInfo` (string)
- `errorCode` (string) — On error: `NOT_FOUND` — no active table with this `tableId`. `NOT_ALLOWED` — the API key's user has no access to the data of this table (the section's permissions in FROGGATE). Scope refusals (filter on a column the key may not read) come back as HTTP 403 — see Errors in the introduction.
- `data` (object)
  - `parameters` (object)
    - `pages` (integer) — Total pages count Example: `1`.
    - `rows` (integer) — Total number of rows matching the filter, across all pages Example: `437`.
    - `unmatchedValues` (array of object) — Present only when `filter.conditions` holds a list of values to find (`in`, or `contains` with a list): for each such condition, the values that no row matching the whole filter matched — across all pages, not only this one. An empty `values` list means every value was found. A `null` of the list (an empty cell) is never listed here, whether an empty cell was found or not.
      - `columnId` (integer) — The condition's column; a condition over several columns has `columnIds` instead. Example: `123`.
      - `columnIds` (array of integer) — Only for a condition over several columns (`columnIds`): its columns. A value is listed when none of them matched it.
      - `operator` (string) — Example: `contains`.
      - `values` (array of one of the variants below) — The values as sent in the condition.
        - variant 1: string
        - variant 2: number
  - `rows` (array of object)
    - `id` (integer) — Unique row ID Example: `1`.
    - `status` (integer) — Status ID Example: `10`.
    - `columns` (object)
      - `123` (object)
        - `columnId` (integer) — Example: `123`.
        - `value` (mixed) — Example: `test`.
        - `valueId` (null|integer) — The option ID on selection columns and the user ID on user columns, including the auto-filled column of who created the record (`value` then holds the option's or the user's name; both null on a record the system created); null on every other column Example: `123`.
        - `valueDisplay` (mixed) — Display value from target table Example: `Text`.
      - `456` (object)
        - `columnId` (integer) — Example: `456`.
        - `value` (mixed) — Example: `test`.
        - `valueId` (null|integer) — The option ID on selection columns and the user ID on user columns, including the auto-filled column of who created the record (`value` then holds the option's or the user's name; both null on a record the system created); null on every other column Example: `123`.
        - `valueDisplay` (mixed) — Display value from target table Example: `Text`.
    - `files` (array of object) — Files attached to the record. Returned only when the API key is allowed to read files on this table (see the File read switch in the key's permissions for that table); otherwise the list is empty. Full-access keys always receive it. The switch is independent of the allowed read columns — attachments belong to the record, not to a column. In a table that limits who sees which file categories, only files the key's user may open in the app are listed.
      - `fileName` (string) — File name Example: `test.jpg`.
      - `fileId` (integer) — Unique file ID Example: `10`.
      - `type` (string) — File type Example: `standard`.
      - `fileCategory` (object, nullable) — File category the file is filed under; null when it has none.
        - `id` (integer) — Example: `4`.
        - `name` (string) — Example: `Smlouva`.
      - `temporaryDownloadUrl` (string) — Temporary link that gives the file with a plain GET request, without the `Authorization` header — from a server, in the user's browser or from a script on a web page. It stops working 60 minutes after this response and until then works for anyone who has it, so take it from a fresh read and never store it, send it on or write it into saved HTML — for a lasting address make the file public and use `publicUrl`. For a download button, read the record again (`filter.id`) when the user clicks and open the link from that answer: a page may stay open longer than the link lives. To show an image on a page, load the content with `fetch` and display it as a blob; every file comes as `application/octet-stream`. An expired link is answered with HTTP 410 and `LINK_EXPIRED`, a link to a file deleted or replaced since with HTTP 404 and `LINK_NOT_VALID` (both in a JSON body, field `error`). Any other failure, such as HTTP 503 with `FILE_NOT_AVAILABLE`, does not mean the file was deleted: try again later, a few times at most. Example: `https://client.froggate.cloud/record-file-download/file?f=10&e=1766332800&s=...`.
      - `publicUrl` (string, nullable) — Lasting address of an image, a video or a PDF that a person made public in FROGGATE (at the file, or by the section's automatic public link); opens for anyone who knows it, usable directly in a page. Null for any other file and once the public link expires. Example: `https://cdn.froggate.cloud/...`.

#### 400 — Error response

Content type `application/json`:

- `status` (string) — Example: `error`.
- `statusInfo` (string) — Example: `API key is invalid for this company`.
- `errorCode` (string) — One of: `BAD_REQUEST`.
- `data` (null)


## POST /dynamic-tables/aggregate-table-rows

**Aggregate table rows**

Computes figures over the rows of a table on the server — per column the sum, average, minimum, maximum and the number of filled cells, plus row counts — optionally grouped by a column, by a date period or by status. Use it for totals, counts, averages, shares and charts instead of reading every row with `get-table-rows` and adding them up in your code: it answers in one call whatever the size of the table.

**Which keys:** a backend key, a login-flow (signed-in user) key and the temporary key an application receives inside a FROGGATE section (`fgs_temp_…`, with the scope of the key it was issued from). A public key gets HTTP 403 — it may only read and insert rows.

**Which rows:** exactly those `get-table-rows` returns with the same `filter` — the key's allowed statuses and columns, and for a signed-in user only their own rows (or a shared table).

**Result:** `rowCount` and `columns` are the totals over all matching rows. With `groupBy` come also `groups` (at most `limit` of them, ordered by their values unless `orderBy` says otherwise), `groupCount` (all groups; absent for a top list over more than 10000 groups) and `truncated`. A figure a column's type does not have is left out, never `null`; `sum`, `avg`, `min` and `max` are `null` when no cell in the group is filled.

**Limits:** one aggregation runs for a limited time — a heavier one is stopped with `AGGREGATION_TIMEOUT`; split it into smaller parts (one call per year or quarter with a date range) and combine the results — sums, counts, minimum and maximum combine exactly, an average is the combined sum divided by the combined `filled` — or group more coarsely. Never present a figure for a narrower part as the answer to the whole question. A caller may run only a few aggregations at once; more come back as `TOO_MANY_REQUESTS` — retry when the earlier ones finish.

### Request body (`application/json`)

- `tableId` (integer, format int64, required) — Example: `25`.
- `columns` (array of integer) — Columns of this table to compute figures for. Each comes back with every figure its type has — a number: `sum`, `avg`, `min`, `max`, `filled`; a date or date and time: `min`, `max`, `filled`; any other column: `filled` (the number of filled cells). List the columns that make sense to add up: a number column that holds an identifier (a registration number, a postcode) is summed too if it is listed. Without `columns` only row counts come back. Only columns the API key can read; any other is refused with HTTP 403 naming it. Max items `20`.
- `groupBy` (array of object) — Splits the rows into groups, one per distinct value; two items group by both (for example month × status). Without it the response carries only the totals. A long-text or image column cannot be grouped by. Max items `2`.
  - `columnId` (integer) — Group by this column of the table. Either `columnId` or `status`, not both. Example: `124`.
  - `dateBucket` (string) — Only for a date or date-and-time column: the period one group covers. Group values are `2026-09-30` (day), `2026-W39` (ISO week), `2026-09` (month), `2026-Q3` (quarter), `2026` (year). One of: `day`, `week`, `month`, `quarter`, `year`. Default: `day`.
  - `status` (boolean) — `true` groups by status. Example: `true`.
- `orderBy` (object) — Orders the groups by a figure instead of by their values (the default, ascending). Needs `groupBy`. With `limit` it gives a top list, for example the ten customers with the highest revenue — also when there are more than 10000 groups (then the response carries no `groupCount`); without `orderBy` that many groups are refused with `TOO_MANY_GROUPS`.
  - `function` (string, required) — `count` orders by the number of rows in a group; the others by that figure of the column in `columnId`. One of: `count`, `sum`, `avg`, `min`, `max`, `filled`. Example: `sum`.
  - `columnId` (integer) — A column listed in `columns`, required for every function except `count`. `sum` and `avg` apply to number columns, `min` and `max` to numbers and dates. Example: `123`.
  - `direction` (string) — One of: `ASC`, `DESC`. Default: `DESC`.
- `limit` (integer) — How many groups to return. `groupCount` and `truncated` in the response say whether there are more; the totals always cover all groups. Minimum `1`, maximum `1000`. Default: `100`.
- `filter` (object) — The same filter as in `get-table-rows` (`status`, `id`, `columnsValues`, `columnsNotNull`, `conditions`) — the figures are computed over exactly the rows `get-table-rows` would return with it.
  - `status` (one of the variants below) — ID of a status, or a list of status IDs, as in `get-table-rows`. Example: `15`.
    - variant 1: integer
    - variant 2: array of integer
  - `columnsValues` (object) — Exact match on column values, as in `get-table-rows`.
  - `columnsNotNull` (array of integer) — Column IDs that must be non-empty.
  - `conditions` (array of object) — Max items `50`.
    - `columnId` (integer) — Column ID — of this table, or of a table this one links to (joined the same way as in `columnsValues`); for `linkedFrom` / `notLinkedFrom` the link column of a table that links to this one. Only a column the API key can read; any other is refused with an error naming it. A condition has `columnId` or `columnIds`, not both. Example: `123`.
    - `columnIds` (array of integer) — Instead of `columnId`: several columns checked by one condition, each as `columnId` would be. A row matches when the condition holds in at least one of them — `{"columnIds": [123, 124, 125], "operator": "contains", "value": "novak"}` finds `novak` in the name, the e-mail or the phone. With `neq`, `notIn` and `notContains` a row matches when it holds in all of them, so none of the columns holds the value. Not with `linkedFrom` / `notLinkedFrom`. Max items `20`.
    - `valueColumnId` (integer) — Instead of `value`: the column of the same row the cell is compared with, for `eq`, `neq`, `gt`, `gte`, `lt` and `lte` — orders finished after their deadline are `{"columnId": 129, "operator": "gt", "valueColumnId": 130}`. Two columns compare when they hold the same kind of value: numbers; dates and dates with time, where a date against a date with time compares days (finished at any time on the deadline day is not after it); and with `eq` / `neq` only, short texts, users (who-added included), links to the same table, or selections (by option name). Any other pair, a long text, or a column compared with itself is refused with `INVALID_PARAMETER`. An empty cell on either side matches no comparison except `neq`, which matches every row `eq` does not. Example: `130`.
    - `operator` (string, required) — - `eq` / `neq` — equal / not equal. `neq` also matches empty cells. - `gt`, `gte`, `lt`, `lte` — greater than, greater or equal, less than, less or equal. - `between` — `value` is `[from, to]`, both included. On a number or a date `from` after `to` is refused with `INVALID_PARAMETER`, not answered with an empty result. - `in` / `notIn` — `value` is a list (at most 1000 values). `notIn` also matches empty cells. On a text column the whole text must equal a value; to find a value inside a longer text, use `contains`. - `contains` — the text contains `value`, ignoring case and diacritics (`dvorak` finds `Dvořák`, `DVOŘÁK` finds `dvorak`). `value` may also be a list of texts (at most 1000): a row matches when its text contains any of them. A whole number in the list is searched for as its digits. - `notContains` — the text contains none of the texts in `value` (a text or a list, as for `contains`). Like `neq`, it also matches empty cells. - `empty` / `notEmpty` — the cell is empty / filled; no `value`. On a text column an empty text counts as empty. - `linkedFrom` / `notLinkedFrom` — the row has / has no record in another table that points to it: `columnId` is that table's link column to this table (listed under `linkedFrom` of this table in `get-active-tables`), no `value`. `conditions` and `status` narrow which of its records count, for example customers without an order this year: `{"columnId": 7458, "operator": "notLinkedFrom", "conditions": [{"columnId": 7460, "operator": "gte", "value": "2026-01-01"}]}`. Only records in the statuses the API key may read in that table count — never a deleted record. That table must be readable to the key as a whole (for a signed-in user only a shared table), and its columns used here readable too; any other column is refused with an error naming it. `contains` and `notContains` with `wholeWord: true` match each text only as whole words: `Pro` finds `Kit-Pro` and `(Pro)`, not `Profil`. Anything that is not a letter or a digit separates words, a text of several words is found with the words in that order, and a long-text column is read without its HTML. `null` in the list of `in`, `notIn`, `contains` or `notContains` stands for an empty cell: `{"operator": "contains", "value": ["test", null]}` finds the cells containing `test` and the empty ones, `{"operator": "notContains", "value": ["test", null]}` the filled cells not containing it. A list of only `null` is the same as `empty` (`in`, `contains`) or `notEmpty` (`notIn`, `notContains`). Which operators a column takes depends on its type: a number, a date and a text take all of them except that `contains` and `notContains` are for texts only; a date and time takes `eq`, `neq`, the ranges and `between`, `empty` and `notEmpty`; a selection, a user, a who-added and a link column take `eq`, `neq`, `in`, `notIn`, `contains`, `notContains`, `empty` and `notEmpty` — `contains` and `notContains` search what the column shows (an option's name, a user's name, the text a link shows), the others compare as described at `value` unless `compareBy` says otherwise; any other column only `empty` and `notEmpty`. A link whose `valueDisplay` is no text (its displayed column holds a number or a date, or a read returns none) refuses `contains` / `notContains` with `INVALID_PARAMETER`. A list of values to find (`in`, or `contains` with a list) is answered by `get-table-rows` with `parameters.unmatchedValues`: the values that no row matching the whole filter equals (`in`) or contains (`contains`), across all pages; a `null` of the list is never listed there. One of: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `between`, `in`, `notIn`, `contains`, `notContains`, `empty`, `notEmpty`, `linkedFrom`, `notLinkedFrom`. Example: `between`.
    - `value` (one of the variants below) — The value to compare with — omitted (or null) for `empty` / `notEmpty`, for `linkedFrom` / `notLinkedFrom` and with `valueColumnId`, a list of two for `between`, a list for `in` / `notIn`, a text or a list of texts for `contains` / `notContains`; `null` in the list of these four stands for an empty cell. A number column takes numbers; a date column a date `YYYY-MM-DD`; a date-and-time column `YYYY-MM-DD HH:MM:SS` or a bare date `YYYY-MM-DD`, which stands for the whole day (`lte 2026-09-30` includes that evening, `eq 2026-09-30` matches any time on that day); a selection column option IDs (as in `get-active-tables` → `possibleValues`; a number or the same digits as text) or option names, and a value that is neither an option ID nor an option name of the column is refused; a user or who-added column user IDs; a link column IDs of rows in the linked table; with `compareBy: "display"` these three take what they show instead (see `compareBy`), and `contains` / `notContains` always a text searched in what they show; a text column a text. Example: `["2026-07-01","2026-09-30"]`.
      - variant 1: string, nullable
      - variant 2: number
      - variant 3: array of one of the variants below
        - variant 1: string, nullable
        - variant 2: number
    - `compareBy` (string) — What a link, selection, user or who-added column is compared by. Left out (or `null`), the condition compares as it always has: a link and a user column by ID, a selection by option ID or option name. - `display` — what the column shows, the same as a read returns: for a link its `valueDisplay` (the linked row's value in the column the link displays), compared with the operators of that column, so a text takes `eq`, `in`, `contains`…, a number or a date also the ranges; for a selection the option name only, so a name made of digits is never taken for an option ID; for a user or who-added column the user's name (`eq` / `in` the whole name, `contains` a part of it; one name may be several users). `{"columnId": 126, "operator": "in", "value": ["Jan Novák", "Petr Dvořák"], "compareBy": "display"}` finds the rows linking to either of them; `{"columnId": 127, "operator": "eq", "value": 2024001, "compareBy": "display"}` the row linking to the order the link shows as `2024001`, whatever that order's ID. - `id` — IDs only: a link's linked row IDs, a selection's option IDs (a name is refused), a user's ID. Not with `contains` / `notContains`, which search text. On any other column `display` changes nothing (it shows what it stores) and `id` is refused with `INVALID_PARAMETER`. A link that shows nothing a read returns, or a value that is no text, number or date, refuses `display`; inside `linkedFrom` so does a link of the linking table to itself. A user or who-added column with `compareBy: "display"` takes a `value`, not a `valueColumnId`. Not on `linkedFrom` / `notLinkedFrom` itself, only on the conditions inside it. One of: `id`, `display`. Example: `display`.
    - `wholeWord` (boolean) — `true` matches each text of `contains` / `notContains` only as whole words, as described at `operator`; with any other operator `true` is refused with `INVALID_PARAMETER`. The whole-word conditions of one read check at most 100 texts times columns together (for example 25 texts in 4 columns), the conditions inside `linkedFrom` included, since each such check costs far more than a plain `contains`; more is refused with `INVALID_PARAMETER`. Default `false` (`null` means the same), which every operator takes. Example: `true`.
    - `conditions` (array of object) — Only with `linkedFrom` / `notLinkedFrom` (anywhere else refused with `INVALID_PARAMETER`): conditions on the records of the linking table, on its own columns, in the same shape as a condition here except that they cannot be `linkedFrom` / `notLinkedFrom`. A record counts when it matches all of them. Max items `50`.
      - `columnId` (integer) — Example: `7460`.
      - `columnIds` (array of integer) — As `columnIds` above, with columns of the linking table. Max items `20`.
      - `operator` (string, required) — One of: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `between`, `in`, `notIn`, `contains`, `notContains`, `empty`, `notEmpty`.
      - `value` (any) — As `value` above.
      - `valueColumnId` (integer) — As `valueColumnId` above, a column of the linking table.
      - `wholeWord` (boolean) — As `wholeWord` above.
      - `compareBy` (string) — As `compareBy` above. One of: `id`, `display`.
    - `status` (one of the variants below) — Only with `linkedFrom` / `notLinkedFrom` (anywhere else refused with `INVALID_PARAMETER`): status ID(s) of the linking table; its records in other statuses do not count. A status the key cannot read there is refused with `INVALID_PARAMETER`. Example: `[12,13]`.
      - variant 1: integer
      - variant 2: array of integer

### Responses

#### 200 — OK response

Content type `application/json`:

- `status` (string) — Example: `ok`.
- `statusInfo` (string)
- `errorCode` (string) — On error: `NOT_FOUND` — no active table with this `tableId`. `NOT_ALLOWED` — the API key's user has no access to the data of this table. `AGGREGATION_TIMEOUT` — the aggregation took too long and was stopped; split it into smaller parts (e.g. by year with a date range) and combine the results, or group more coarsely. `TOO_MANY_GROUPS` — the grouping produces more than 10000 groups and no `orderBy` was given; for a top list add `orderBy` and `limit`, otherwise group by a column with fewer distinct values or use a coarser `dateBucket`. `TOO_MANY_REQUESTS` — other aggregations of the same caller are still running; retry when they finish. A column the key may not read (in `columns`, `groupBy` or the filter) comes back as HTTP 403 — see Errors in the introduction.
- `data` (object)
  - `tableId` (integer) — Example: `25`.
  - `rowCount` (integer) — Number of rows matching the filter. Example: `1250`.
  - `columns` (array of object) — Totals over all matching rows, one item per column in `columns`, in the same order.
    - `columnId` (integer) — Example: `123`.
    - `sum` (number, nullable) — Number columns only. Example: `184250.5`.
    - `avg` (number, nullable) — Number columns only — the sum divided by the number of filled cells. Example: `1771.64`.
    - `min` (any, nullable) — Number, date and date-and-time columns only (a date as `YYYY-MM-DD`, a date and time as `YYYY-MM-DD HH:MM:SS`). Example: `12`.
    - `max` (any, nullable) — Number, date and date-and-time columns only. Example: `9800`.
    - `filled` (integer) — Number of filled cells (an empty text counts as empty). Example: `104`.
  - `groupBy` (array of object) — The grouping as applied (with the default `dateBucket` filled in). Present only with `groupBy`.
  - `groupCount` (integer) — Number of all groups. Present only with `groupBy`, and absent for a top list (`orderBy` + `limit`) over more than 10000 groups — then only `truncated` says there are more. Example: `12`.
  - `truncated` (boolean) — True when more groups exist than `limit` returned. Present only with `groupBy`.
  - `groups` (array of object) — Present only with `groupBy`.
    - `keys` (array of object) — One item per `groupBy` item, in its order. `value` is the group's value: a period for a date bucket, the option name for a selection, the user's name for a user or who-added column, the linked row's display value for a link column, the status name for the status; `null` for empty cells. A selection, user, who-added, link and status key also carries `id` (option, user, linked row, status).
      - `value` (mixed) — Example: `2026-03`.
      - `id` (integer, nullable)
    - `rowCount` (integer) — Example: `104`.
    - `columns` (array of object)
      - `columnId` (integer) — Example: `123`.
      - `sum` (number, nullable) — Number columns only. Example: `184250.5`.
      - `avg` (number, nullable) — Number columns only — the sum divided by the number of filled cells. Example: `1771.64`.
      - `min` (any, nullable) — Number, date and date-and-time columns only (a date as `YYYY-MM-DD`, a date and time as `YYYY-MM-DD HH:MM:SS`). Example: `12`.
      - `max` (any, nullable) — Number, date and date-and-time columns only. Example: `9800`.
      - `filled` (integer) — Number of filled cells (an empty text counts as empty). Example: `104`.

#### 400 — Error response

Content type `application/json`:

- `status` (string) — Example: `error`.
- `statusInfo` (string) — Example: `API key is invalid for this company`.
- `errorCode` (string) — One of: `BAD_REQUEST`.
- `data` (null)


## POST /dynamic-tables/insert-column-selection-value

**Insert column selection value**

Add new selection value to column.

### Request body (`application/json`)

- `tableId` (integer, format int64, required) — Example: `25`.
- `columnId` (integer, required) — Example: `15`.
- `value` (string, required) — Value of selection. If value with same name is already added, new value is not added Example: `test`.

### Responses

#### 200 — OK response

Content type `application/json`:

- `status` (string) — Example: `ok`.
- `statusInfo` (string)
- `errorCode` (string) — On error: `NOT_FOUND` — no column with this ID in the table. Read the current IDs from `get-active-tables`.
- `data` (object)
  - `valueId` (integer) — Unique selection value ID Example: `1`.

#### 400 — Error response

Content type `application/json`:

- `status` (string) — Example: `error`.
- `statusInfo` (string) — Example: `API key is invalid for this company`.
- `errorCode` (string) — One of: `BAD_REQUEST`.
- `data` (null)


## POST /dynamic-tables/run-action

**Run action**

Execute a configured table action (e.g. generating PDF labels) on one or more rows — the same operation a user triggers from the table, with the same configuration. The caller only picks the rows (and optionally a count); what the action does is fully defined by its configuration in the section settings.

**Which actions can be called:** only action types enabled for API execution by FROGGATE, and only actions granted to your API key (Settings → API → key detail → the allowed table's detail → Allowed actions; a full-access key may run every API-enabled action). An action the section restricts to selected users and roles runs only when the user the key belongs to is among them, whatever the key's access. The executable actions, their IDs and limits are listed per table in the `actions` field of `get-active-tables`.

**Row conditions:** every row must belong to the action's table, must not be deleted, and its current status must be allowed — both by the key's table status scope and by the per-action status list. A key restricted to a specific user may only process that user's rows.

**Result:** depends on the action — `resultType: "file"` returns the generated file base64-encoded in `data.contentBase64` (one file covering all requested rows), `resultType: "message"` returns a text result (for actions processing rows one by one, a per-row `results` list). A file result is all-or-nothing: it either covers every requested row or the call fails as a whole with `data: null`.

**Partial failure:** an action processing rows one by one may fail on some rows and succeed on others. The response then has `status: "error"` (HTTP 200) with `errorCode: "ACTION_PARTIALLY_FAILED"` (`"ACTION_FAILED"` when every row failed) and — unlike every other error — `data` stays populated: `processedRowIds` lists the rows that ran (executed rows are never rolled back), `errors` the failed rows with a per-row reason. After a partial failure re-send only the rows missing from `processedRowIds`, never the whole batch. A partial-failure response never contains `contentBase64`.

### Request body (`application/json`)

- `actionId` (integer, required) — ID of the action to execute. Your key's executable actions (with their IDs and limits) are listed per table in the `actions` field of get-active-tables. Example: `123`.
- `rowIds` (array of integer, required) — IDs of the rows to process. All rows must belong to the action's table, must not be deleted, and must be in a status the action is enabled for. The per-call maximum is the action's `maxRows` from get-active-tables.
- `count` (integer) — Optional. How many items to produce per row (e.g. number of labels). Accepted only by actions with `acceptsCount = true` — sending it to other actions is an error, not ignored. Range 1–`maxCount`; rows × count must not exceed `maxTotalItems`. Example: `4`.

### Responses

#### 200 — OK response

Content type `application/json`:

- `status` (string) — Example: `ok`.
- `statusInfo` (string) — Example: `Action executed`.
- `errorCode` (string, nullable) — Null on success. Error codes: `ACTION_FAILED` (the action rejected the request or failed as a whole), `ACTION_PARTIALLY_FAILED` (a per-row action failed on some rows — see `data.errors`; processed rows are NOT rolled back), `ACTION_NOT_CONFIGURED` (the action's configuration in the section is incomplete), `LIMIT_EXCEEDED` (too many rows or rows × count over the limit), `NOT_FOUND` (unknown action / row, deleted row, or an action not executable through the API). With `ACTION_PARTIALLY_FAILED` — and with `ACTION_FAILED` from a per-row action — `data` stays populated (`processedRowIds`, `results`, `errors`); every other error has `data: null`. Example: `null`.
- `data` (object)
  - `resultType` (string) — One of: `file`, `message`.
  - `fileName` (string) — Suggested file name including extension. Only for `file` results. Example: `labels.pdf`.
  - `fileType` (string) — File extension. Only for `file` results. Example: `pdf`.
  - `contentBase64` (string) — The generated file, base64-encoded. Only for `file` results.
  - `message` (string, nullable) — Text result of the action. Only for `message` results of actions processing all rows in one run.
  - `results` (array of object) — Per-row results. Only for `message` results of actions processing rows one by one.
    - `rowId` (integer)
    - `message` (string, nullable)
  - `errors` (array of object) — Rows the action failed on. Present only with `ACTION_PARTIALLY_FAILED` / `ACTION_FAILED` of per-row actions.
    - `rowId` (integer)
    - `error` (string)
  - `processedRowIds` (array of integer) — Rows the action actually processed.

#### 400 — Error response

Content type `application/json`:

- `status` (string) — Example: `error`.
- `statusInfo` (string) — Example: `API key is invalid for this company`.
- `errorCode` (string) — One of: `BAD_REQUEST`.
- `data` (null)

#### 403 — Scope refusal — the call is outside what the API key is allowed to do

Content type `application/json`:

- `status` (string) — Example: `error`.
- `statusInfo` (string) — Example: `This action is not in the allowed actions list of this API key`.
- `errorCode` (string) — `ACTION_NOT_ALLOWED` — the action is not granted to this API key, or the action may be run only by selected users and roles and the user this key belongs to is not among them (this applies to a full-access key too). `TABLE_NOT_ALLOWED` — no read access to the action's table, or the table cannot be used with this key type. `ROW_STATUS_NOT_ALLOWED` — a row's current status is outside the key's table-level or per-action status list. `ROW_NOT_ALLOWED` — a row does not belong to the logged-in user. `BAD_REQUEST` — other refusals (origin/IP restrictions, endpoint not available for this key type). One of: `ACTION_NOT_ALLOWED`, `TABLE_NOT_ALLOWED`, `ROW_STATUS_NOT_ALLOWED`, `ROW_NOT_ALLOWED`, `BAD_REQUEST`.
- `data` (null)
