# Data Viewer

CellForge opens tabular files straight from the Files browser without a
notebook — useful for sanity-checking a CSV before importing it into
pandas, or just scrolling through a Parquet file.

Click any supported file in the Files tab and the viewer takes over —
schema across the top, paginated rows below, per-column stats on demand.

## Supported formats

| Extension | Reader | Notes |
|---|---|---|
| `.csv`, `.tsv`, `.txt` | `CsvReader` | Header row required (no `header=None` mode). Delimiter auto-detected — `,`, `\t`, `;`. Row count is computed lazily on first sort and cached. |
| `.jsonl`, `.ndjson` | `JsonlReader` | Streaming — one JSON object per line. Schema unioned across all rows during preview. |
| `.json` | `JsonlReader` (array mode) | Top-level JSON array of objects. Loaded fully into memory; for huge files prefer JSONL. |
| `.parquet`, `.pq` | `ParquetReader` | Schema and row count come from footer metadata — both are instant regardless of file size. Numeric columns get a typed render; complex types fall back to a string preview. |

Files outside this list aren't opened by the viewer (the Files browser
falls back to "download" for them).

## Column types

The schema-inference pass labels each column with one of:

| Type | Detection |
|---|---|
| `int` | Every non-empty cell parses as `i64`. |
| `float` | At least one cell has a fractional part; everything else still numeric. |
| `bool` | Cells are case-insensitive `true`/`false` only. |
| `date` | Matches `YYYY-MM-DD`, `YYYY-MM-DD HH:MM:SS`, or `YYYY-MM-DDTHH:MM:SS`. Not normalised — shown as-is. |
| `string` | Default. Anything that didn't fit a stricter type. |
| `null` | Every sampled row was empty in this column. |

`nullable: true` is set whenever any sampled cell was empty — drives an
italicised "null" render distinct from an actual empty-string cell.

## Pagination, sort, filter

- **Pagination** — 500 rows per page by default, capped at 5000 with the
  `limit` query parameter on `/api/data/preview/<path>`.
- **Sort** — click a column header. The backend sorts at the reader
  layer (full pass for CSV/JSONL on first sort, footer-metadata for
  Parquet), so paging through a sorted dataset doesn't re-sort.
- **Filter / hide** — frontend-only, applied after rows arrive. Useful for
  narrowing the visible columns; doesn't push down to the file format.

## Per-column stats

Click the "Stats" toggle next to a column header to compute:

| Stat | When |
|---|---|
| `count` | Always — non-null cell count. |
| `null_count` | Always — empty cell count. |
| `distinct` | When the column is `bool`, `string`, or `date` (skipped for high-cardinality numeric). |
| `min`, `max` | Always (lexical for strings/dates, native for numeric). |
| `mean` | Numeric columns only. |

The stats pass is one full read of the file — the viewer fetches it
lazily on toggle, so ordinary scrolling pays nothing.

## HTTP API

The viewer is also a public-ish HTTP surface — same auth as the rest of
the API:

```
GET  /api/data/preview/<path>?offset=0&limit=500&sort_col=2&sort_dir=desc
GET  /api/data/stats/<path>
```

Both routes:

- Require a valid JWT cookie (same auth middleware as `/api/notebooks/*`).
- Resolve `<path>` via the per-user workspace `safe_resolve` (no traversal
  outside the caller's notebook dir).
- Return `422 Unprocessable Entity` for an unsupported extension or a
  malformed file.

Useful when you want to slice through a dataset from a script without
loading it into a kernel.

## Limits and caveats

- Files larger than your available RAM may take a while to schema-infer
  on first open — CSV/JSONL do a sampling pass over the first N rows
  (Parquet doesn't care).
- The viewer doesn't write — it's read-only by design. To modify a file,
  open it in a notebook with the kernel of your choice.
- Sorting a 10-million-row CSV will take a moment on the first request
  (cached after that). For repeated analytical work on big files,
  convert to Parquet.
