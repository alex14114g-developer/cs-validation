# Spec: CSV Change Validation Page

Implements the scope in `docs/scope/csv-validation-page.md`. One self-contained `.html` file (inline CSS/JS, no build step, no network calls).

---

## 1. CSV parsing

**Input:** raw file text (UTF-8), from drag-and-drop or `<input type="file">`.

**Rules:**

- Parse with a proper CSV reader (handles double-quoted fields, embedded commas inside quotes, and `""` as an escaped quote). Never split on a bare comma.
- Split the file into lines first, preserving **blank lines** (a line with zero characters after removing a trailing `\r`), since blank-line count is structurally meaningful.
- A line consisting only of commas with empty fields (e.g. `,,`) counts as a **structural blank line** for group/section detection, since the sample file uses this form.

**Acceptance criteria:**

- [ ] A field containing a comma inside double quotes is read as one value, not split.
- [ ] A doubled quote `""` inside a quoted field decodes to a single `"`.
- [ ] Leading/trailing blank lines at the very start/end of the file don't crash the parser.
- [ ] Parsing `validation-example1.csv` produces exactly one group with the structure in section 2.

---

## 2. Group / section model

Walk the parsed lines top to bottom, assembling one **group** object at a time:

```
Group {
  inputLineHeader: string[]       // columns of the InputLine header row
  testInfo: string[]              // one row of values under that header
  header1: {
    columns: string[]
    original: Row[]               // zero or more
    updated: Row[]                // zero or more
  }
  header2: {
    columns: string[]
    original: Row[]
    updated: Row[]
  }
  errors: string[]                // raw error lines, unparsed beyond CSV split
}
Row = string[]                    // raw cell values for one data row
```

**State machine per group**, consuming lines in order:

1. Expect a header row whose first column is exactly `InputLine`. This both ends scanning for a new group and starts it.
2. Next line → `testInfo`.
3. Expect exactly 1 blank line.
4. Next non-blank line → `header1.columns`.
5. Consume data rows into `header1.original` until a blank line is hit.
6. Expect a **second consecutive** blank line (confirms this is the Original→Updated transition, not a group boundary).
7. Consume data rows into `header1.updated` until a blank line is hit.
8. Expect exactly 1 blank line.
9. Next non-blank line → `header2.columns`.
10. Repeat steps 5–7 for `header2.original` / `header2.updated`.
11. Expect exactly 1 blank line.
12. Consume any remaining lines as `errors` **until** either EOF or a line whose first column is `InputLine` (start of the next group).

**Acceptance criteria:**

- [ ] A file with a single group matching `validation-example1.csv` parses into one `Group` with `header1.original.length === 2`, `header1.updated.length === 3`, `header2.original.length === 1`, `header2.updated.length === 1`, `errors.length === 1`.
- [ ] A file with two groups back-to-back (second group starting immediately with a new `InputLine` header, no gap) parses into two `Group` objects.
- [ ] Zero Original rows and/or zero Updated rows for a header block is valid (empty array, not an error).
- [ ] A header block consuming a single blank line (not double) before its Updated rows is caught as a malformed-group warning, not a silent misparse.

---

## 3. Diff engine

Runs independently on `header1` and on `header2` for a given group (same algorithm, called twice with different data).

**Input:** `{ columns, original: Row[], updated: Row[] }` **Output:**

```
DiffResult {
  entries: Array<
    | { type: "changed", id: string, originalRow: Row, updatedRow: Row, diffColumns: number[] }
    | { type: "new", id: string, updatedRow: Row }
    | { type: "unchanged", id: string, originalRow: Row, updatedRow: Row }
  >
  missingWarnings: string[]
}
```

`entries` preserves the **file order of the Updated rows** — this is the single ordered list the renderer draws from for both the differ-only view and the "Show all rows" view.

**Algorithm:**

1. Build a map of Original rows keyed by `row[0]` (id).
2. Walk the Updated rows **in file order**. For each:
   - If the id exists in the Original map → compare row values (rule 3) and append a `changed` or `unchanged` entry.
   - If the id does **not** exist in the Original map → append a `new` entry.
3. **Value compare**, per column index, Original vs Updated:
   - Trim leading/trailing whitespace from both values before comparing.
   - Compare the trimmed values **case-sensitively**, exact string match.
   - If not equal → record this column index in `diffColumns`.
   - Zero `diffColumns` → `unchanged` entry; one or more → `changed` entry.
4. Every Original id is assumed present in Updated (per scope); if one isn't, add a line to `missingWarnings` (surfaced, not silently dropped) rather than crash.

**Acceptance criteria:**

- [ ] Given header1 from the sample (`id=1,2,3` unchanged; `id=3,5,""` vs `id=3,5,7`; new `id=4,5,""`), entries include `{type: "unchanged", id: "1"}`, `{type: "changed", id: "3", diffColumns: [2]}`, and `{type: "new", id: "4"}`, in that file order.
- [ ] Given header2 from the sample (`id=1,22,2026-01-01` vs `id=1,23,2026-01-01`), entries include `{type: "changed", id: "1", diffColumns: [1]}`.
- [ ] A value differing only in leading/trailing spaces (`"5"` vs `" 5 "`) produces **no** diff (`unchanged`, not `changed`).
- [ ] A value differing only in case (`"Apple"` vs `"apple"`) **does** produce a diff.
- [ ] An Original id missing from Updated is surfaced in `missingWarnings`, not thrown as an exception that halts rendering.

---

## 4. Color assignment

- Each **Original/Updated pair** (one id's changed row) is assigned a **single color**, drawn from a fixed palette via a deterministic hash of the row id. Every differing cell within that pair — on both the Original and Updated side, whichever columns differ — uses that one color. Columns are not individually colored; the color identifies the pair, not the column.
- Two different ids are visually distinguishable from each other (different hash → likely different color), but all diffs belonging to the *same* id share one color.
- The **"Original" and "Updated" row-label cells themselves are always colored** with the pair's color, unconditionally — not only when that specific column has a diff, since the label cell has no "diff" state of its own; it simply marks which pair the row belongs to.
- Assignment is **deterministic** — the same id always produces the same color while the file is loaded — not random per render.
- Column 0 (the id column) is never colored.
- Palette must be colorblind-considerate (don't rely on red/green alone); use a qualitative palette (e.g. Okabe-Ito or similar) with at least 6 distinct colors before repeating.
- New-row highlight (yellow) is reserved and never reused as a diff color, to keep the two meanings visually distinct.

**Acceptance criteria:**

- [ ] Re-rendering the same loaded file twice assigns identical colors to the same id.
- [ ] Within one changed pair, every differing cell (Original and Updated, any column) is the same color.
- [ ] The "Original" and "Updated" label cells are colored even though they are not themselves a data column with a diff.
- [ ] The yellow used for new rows does not appear in the diff palette.

---

## 5. Rendering / view modes

Each group is labeled **"Input N"** in the UI (not "Group N"), using its `testInfo` row values paired with the `inputLineHeader` column names (e.g. `employee id: 1`). The `InputLine` column itself is **omitted** from this label — it's a structural marker for the parser, not information to show the user.

**Default view — Single Input:**

- A `<select>` (or equivalent) listing every group by its "Input N: ..." label, built from its testInfo row.
- On file load, the select is populated and the first input is rendered automatically — no extra click needed to see results.
- Selecting a different option re-renders just that input's header1/header2 sections.

**Alternate view — All Inputs:**

- Render every input in file order, each visually separated (heading/ divider) and labeled the same way.
- A toggle/button switches between "Single Input" (default) and "All Inputs" mode without reloading the file.

**Both modes, for each rendered input:**

- Render header1's results then header2's results as two clearly separated tables/sections (each labeled with its own column names).
- By default, only `changed` and `new` entries are rendered (`unchanged` entries are filtered out). If a dataset has neither, show a brief "no differences" line instead of an empty table.

**"Show all rows" option:**

- A checkbox/toggle, off by default, applies to the whole page (both datasets, in whichever view mode is active).
- When on, every entry is rendered, but **grouped and reordered**: all `changed` and `new` entries first (in their relative file order), followed by all `unchanged` entries (in their relative file order) — not interleaved in strict file order.
- An `unchanged` entry renders as a **single row** (Original and Updated are identical, so there's nothing to compare side by side), labeled distinctly (e.g. "—") and shown with **no highlight color** — visually muted/plain so it doesn't compete with real diffs.
- If a dataset has zero rows at all, show "No rows." instead of "No differences."
- Toggling the option re-renders the current view immediately, without reloading the file.

**Row rendering (both modes, both changed and new rows):**

- Show the Original row and the Updated row as two rows in the table, in their natural column order (no side-by-side value extraction).
- For a changed row: highlight only the cells at `diffColumns` indexes, on both the Original and Updated row, each in that column's assigned color.
- For a new row: highlight the entire Updated row in yellow; there is no Original row to show for it.

**Errors:**

- Not shown by default.
- Each group has a per-group control (e.g. "Show N errors") that reveals its `errors` lines as plain text when clicked, and hides them again on second click.

**Acceptance criteria:**

- [ ] Loading `validation-example1.csv` with no interaction shows the Single Input view with its one input already selected and rendered: header1 showing the id=3 change (period column highlighted) and id=4 new row (yellow), header2 showing the id=1 change (code column highlighted).
- [ ] The one error line is not visible until its input's "show errors" control is used.
- [ ] Switching to All Inputs mode reproduces the same content for that input as the Single Input view did.
- [ ] A dataset with zero changed/new rows renders a "no differences" message rather than an empty table.
- [ ] Turning on "Show all rows" reveals the `id=1` row in header1 (and any other untouched rows) as a plain, unhighlighted single row, appearing **after** all changed/new rows in that dataset, not interleaved.
- [ ] Turning "Show all rows" back off returns to the differ-only view without needing to reload the file.

---

## 6. Loading

- A visible drop zone plus a standard file input (`<input type="file" accept=".csv">`), either one usable.
- Loading a new file fully replaces the current view (single file at a time, per scope).
- Non-CSV or unparseable files show a plain error message, not a silent blank page.

**Acceptance criteria:**

- [ ] Dropping a `.csv` file renders its content.
- [ ] Dropping an empty file shows a "no groups found" message, not a crash.
- [ ] Loading a second file replaces the first file's view entirely.

---

## 7. Explicitly out of scope (unchanged from scope doc)

No editing, no CSV export, no multi-file merge, no server component, no summary/count view.