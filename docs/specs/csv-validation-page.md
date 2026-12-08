# Spec: CSV Change Validation Page

Implements the scope in `docs/scope/csv-validation-page.md`. One
self-contained `.html` file (inline CSS/JS, no build step, no network calls).

---

## 1. CSV parsing

**Input:** raw file text (UTF-8), from drag-and-drop or `<input type="file">`.

**Rules:**
- Parse with a proper CSV reader (handles double-quoted fields, embedded
  commas inside quotes, and `""` as an escaped quote). Never split on a bare
  comma.
- Split the file into lines first, preserving **blank lines** (a line with
  zero characters after removing a trailing `\r`), since blank-line count is
  structurally meaningful.
- A line consisting only of commas with empty fields (e.g. `,,`) counts as a
  **structural blank line** for group/section detection, since the sample
  file uses this form.

**Acceptance criteria:**
- [ ] A field containing a comma inside double quotes is read as one value,
      not split.
- [ ] A doubled quote `""` inside a quoted field decodes to a single `"`.
- [ ] Leading/trailing blank lines at the very start/end of the file don't
      crash the parser.
- [ ] Parsing `appointments-single-group.csv` produces exactly one group with the
      structure in section 2.
- [ ] Parsing `appointments-multiple-group.csv` produces exactly two groups with the single group
      structure in section 2.

---

## 2. Group / section model

Walk the parsed lines top to bottom, assembling one **group** object at a
time:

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
1. Expect a header row whose first column is exactly `InputLine`. This both
   ends scanning for a new group and starts it.
2. Next line → `testInfo`.
3. Expect exactly 1 blank line.
4. Next non-blank line → `header1.columns`.
5. Consume data rows into `header1.original` until a blank line is hit.
6. Expect a **second consecutive** blank line (confirms this is the
   Original→Updated transition, not a group boundary).
7. Consume data rows into `header1.updated` until a blank line is hit.
8. Expect exactly 1 blank line.
9. Next non-blank line → `header2.columns`.
10. Repeat steps 5–7 for `header2.original` / `header2.updated`.
11. Expect exactly 1 blank line.
12. Consume any remaining lines as `errors` **until** either EOF or a line
    whose first column is `InputLine` (start of the next group).

**Acceptance criteria:**
- [ ] A file with a single group matching `validation-example1.csv` parses
      into one `Group` with `header1.original.length === 2`,
      `header1.updated.length === 3`, `header2.original.length === 1`,
      `header2.updated.length === 1`, `errors.length === 1`.
- [ ] A file with two groups back-to-back (second group starting immediately
      with a new `InputLine` header, no gap) parses into two `Group` objects.
- [ ] Zero Original rows and/or zero Updated rows for a header block is valid
      (empty array, not an error).
- [ ] A header block consuming a single blank line (not double) before its
      Updated rows is caught as a malformed-group warning, not a silent
      misparse.

---

## 3. Diff engine

Runs independently on `header1` and on `header2` for a given group (same
algorithm, called twice with different data).

**Input:** `{ columns, original: Row[], updated: Row[] }`
**Output:**
```
DiffResult {
  changedRows: Array<{
    id: string
    originalRow: Row
    updatedRow: Row
    diffColumns: number[]        // column indexes that differ
  }>
  newRows: Array<{
    id: string
    updatedRow: Row
  }>
}
```

**Algorithm:**
1. Build a map of Original rows keyed by `row[0]` (id).
2. Build a map of Updated rows keyed by `row[0]` (id).
3. For every id in the Updated map:
   - If the id exists in the Original map → compare row values; see rule 4.
   - If the id does **not** exist in the Original map → add to `newRows`.
4. **Value compare**, per column index, Original vs Updated:
   - Trim leading/trailing whitespace from both values before comparing.
   - Compare the trimmed values **case-sensitively**, exact string match.
   - If not equal → record this column index in `diffColumns`.
   - If a row has any `diffColumns`, add it to `changedRows`. Rows with zero
     diffColumns are **not** included (nothing to show).
5. Every Original id is assumed present in Updated (per scope); if one isn't,
   treat it as a data warning (surfaced, not silently dropped) rather than a
   crash.

**Acceptance criteria:**
- [ ] Given header1 from the sample (`id=1,2,3` unchanged; `id=3,5,""` vs
      `id=3,5,7`; new `id=4,5,""`), the diff engine returns
      `changedRows = [{id: "3", diffColumns: [2]}]` and
      `newRows = [{id: "4", ...}]`. `id=1` is excluded (no diff).
- [ ] Given header2 from the sample (`id=1,22,2026-01-01` vs
      `id=1,23,2026-01-01`), returns `changedRows = [{id: "1",
      diffColumns: [1]}]`.
- [ ] A value differing only in leading/trailing spaces (`"5"` vs `" 5 "`)
      produces **no** diff.
- [ ] A value differing only in case (`"Apple"` vs `"apple"`) **does**
      produce a diff.
- [ ] An Original id missing from Updated is surfaced as a warning, not
      thrown as an exception that halts rendering.

---

## 4. Color assignment

- On loading a group's header1 (or header2) columns, assign each column
  index (except column 0, the id) a color from a **fixed palette**, cycling
  if there are more columns than palette entries.
- Assignment is **deterministic by column index** within one dataset — same
  column always gets the same color while the file is loaded — not random
  per render.
- Palette must be colorblind-considerate (don't rely on red/green alone);
  use a qualitative palette (e.g. Okabe-Ito or similar) with at least 6
  distinct colors before repeating.
- New-row highlight (yellow) is reserved and never reused as a per-column
  diff color, to keep the two meanings visually distinct.

**Acceptance criteria:**
- [ ] Re-rendering the same loaded file twice assigns identical colors to
      the same columns.
- [ ] The yellow used for new rows does not appear in the per-column
      palette.

---

## 5. Rendering / view modes

**Default view — All Groups:**
- Render every group in file order.
- Each group is visually separated (heading/divider) and labeled with its
  full `testInfo` row values (e.g. `NULL, 1`), using the `inputLineHeader`
  column names as labels (e.g. `InputLine: NULL, employee id: 1`).
- Within each group, render header1's results then header2's results as two
  clearly separated tables/sections (each labeled with its own column
  names).
- Only rows with something to show are rendered: `changedRows` and
  `newRows`. If a dataset has neither, show a brief "no differences" line
  instead of an empty table.

**Alternate view — Single Group:**
- A `<select>` (or equivalent) listing every group by its testInfo label.
- Selecting one re-renders just that group's header1/header2 sections, same
  rendering rules as above.
- A toggle/button switches between "All Groups" (default) and "Single
  Group" mode without reloading the file.

**Row rendering (both modes, both changed and new rows):**
- Show the Original row and the Updated row as two rows in the table, in
  their natural column order (no side-by-side value extraction).
- For a changed row: highlight only the cells at `diffColumns` indexes, on
  both the Original and Updated row, each in that column's assigned color.
- For a new row: highlight the entire Updated row in yellow; there is no
  Original row to show for it.

**Errors:**
- Not shown by default.
- Each group has a per-group control (e.g. "Show N errors") that reveals its
  `errors` lines as plain text when clicked, and hides them again on
  second click.

**Acceptance criteria:**
- [ ] Loading `validation-example1.csv` with no interaction shows the All
      Groups view with one group, header1 showing the id=3 change (period
      column highlighted) and id=4 new row (yellow), header2 showing the
      id=1 change (code column highlighted).
- [ ] The one error line is not visible until its group's "show errors"
      control is used.
- [ ] Switching to Single Group mode and selecting the group reproduces the
      same content as the All Groups view for that group.
- [ ] A dataset with zero changed/new rows renders a "no differences"
      message rather than an empty table.

---

## 6. Loading

- A visible drop zone plus a standard file input (`<input type="file"
  accept=".csv">`), either one usable.
- Loading a new file fully replaces the current view (single file at a
  time, per scope).
- Non-CSV or unparseable files show a plain error message, not a silent
  blank page.

**Acceptance criteria:**
- [ ] Dropping a `.csv` file renders its content.
- [ ] Dropping an empty file shows a "no groups found" message, not a crash.
- [ ] Loading a second file replaces the first file's view entirely.

---

## 7. Explicitly out of scope (unchanged from scope doc)

No editing, no CSV export, no multi-file merge, no server component, no
summary/count view.
