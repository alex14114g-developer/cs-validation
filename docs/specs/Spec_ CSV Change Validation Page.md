# Spec: Cornerstone Changes Review

Implements the scope in `docs/scope/csv-validation-page.md`. One self-contained `.html` file (inline CSS/JS, no build step, no network calls). Displayed page title: **"Cornerstone Changes Review"**.

Each structural unit parsed from the file (InputLine header + test-info + header1 pair + header2 pair + errors) is called an **input changes group** throughout this spec and the scope doc. In the UI, each one is labeled with the short prefix **"Line N"** (e.g. "Line 1: employee id: 1") rather than spelling out "input changes group" every time.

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
- [ ] Parsing `validation-example1.csv` produces exactly one input changes group with the structure in section 2.

---

## 2. Input changes group / section model

Walk the parsed lines top to bottom, assembling one **input changes group** object at a time:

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

**State machine per input changes group**, consuming lines in order:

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

- [ ] A file with a single input changes group matching `validation-example1.csv` parses into one `Group` with `header1.original.length === 2`, `header1.updated.length === 3`, `header2.original.length === 1`, `header2.updated.length === 1`, `errors.length === 1`.
- [ ] A file with two input changes groups back-to-back (second group starting immediately with a new `InputLine` header, no gap) parses into two `Group` objects.
- [ ] Zero Original rows and/or zero Updated rows for a header block is valid (empty array, not an error).
- [ ] A header block consuming a single blank line (not double) before its Updated rows is caught as a malformed-group warning, not a silent misparse.

---

## 3. Diff engine

Runs independently on `header1` and on `header2` for a given input changes group (same algorithm, called twice with different data).

**Input:** `{ columns, original: Row[], updated: Row[] }` **Output:**

```
DiffResult {
  entries: Array<
    | { type: "changed",   id: string, originalRow: Row, updatedRow: Row, diffColumns: number[] }
    | { type: "new",       id: string, updatedRow: Row }
    | { type: "missing",   id: string, originalRow: Row }
    | { type: "unchanged", id: string, originalRow: Row, updatedRow: Row }
  >
}
```

`entries` is built by walking the Updated rows in file order (producing `changed`/`unchanged`/`new` entries), then appending any ids found in Original but absent from Updated as `missing` entries, in Original's file order. This raw order is intermediate state; section 5 defines the display order actually rendered.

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
4. After walking Updated, walk the Original map: any id **not** seen in Updated → append a `missing` entry (`{ type: "missing", id, originalRow }`). This replaces the earlier "missing id" warning message entirely — a missing id is now a row the user sees and reviews, not a text warning.

**Acceptance criteria:**

- [ ] Given header1 from the sample (`id=1,2,3` unchanged; `id=3,5,""` vs `id=3,5,7`; new `id=4,5,""`), entries include `{type: "unchanged", id: "1"}`, `{type: "changed", id: "3", diffColumns: [2]}`, and `{type: "new", id: "4"}`.
- [ ] Given header2 from the sample (`id=1,22,2026-01-01` vs `id=1,23,2026-01-01`), entries include `{type: "changed", id: "1", diffColumns: [1]}`.
- [ ] A value differing only in leading/trailing spaces (`"5"` vs `" 5 "`) produces **no** diff (`unchanged`, not `changed`).
- [ ] A value differing only in case (`"Apple"` vs `"apple"`) **does** produce a diff.
- [ ] An Original id missing from Updated produces a `missing` entry with that id's `originalRow`, not an exception and not a text warning.

---

## 4. Color assignment

- Each **Original/Updated pair** (one id's changed row) is assigned a **single color**, drawn from a fixed palette via a deterministic hash of the row id. Every differing cell within that pair — on both the Original and Updated side, whichever columns differ — uses that one color. Columns are not individually colored; the color identifies the pair, not the column.
- Two different ids are visually distinguishable from each other (different hash → likely different color), but all diffs belonging to the *same* id share one color.
- The **"Original" and "Updated" row-label cells themselves are always colored** with the pair's color, unconditionally — not only when that specific column has a diff, since the label cell has no "diff" state of its own; it simply marks which pair the row belongs to.
- Assignment is **deterministic** — the same id always produces the same color while the file is loaded — not random per render.
- Column 0 (the id column) is never colored.
- Palette must be colorblind-considerate (don't rely on red/green alone); use a qualitative palette (e.g. Okabe-Ito or similar) with at least 6 distinct colors before repeating.
- New-row highlight (yellow) and missing-row styling (strikethrough, see section 5) are reserved and never reused as a diff color, to keep all three meanings visually distinct.

**Acceptance criteria:**

- [ ] Re-rendering the same loaded file twice assigns identical colors to the same id.
- [ ] Within one changed pair, every differing cell (Original and Updated, any column) is the same color.
- [ ] The "Original" and "Updated" label cells are colored even though they are not themselves a data column with a diff.
- [ ] The yellow used for new rows does not appear in the diff palette.

---

## 5. Rendering / view modes

Each input changes group is labeled **"Line N"** in the UI, using its `testInfo` row values paired with the `inputLineHeader` column names (e.g. `employee id: 1`). The `InputLine` column itself is **omitted** from this label — it's a structural marker for the parser, not information to show the user.

**Default view — Single Line:**

- A `<select>` (or equivalent) listing every input changes group by its "Line N: ..." label, built from its testInfo row.
- On file load, the select is populated and the first line is rendered automatically — no extra click needed to see results.
- Selecting a different option re-renders just that line's header1/header2 sections.

**Alternate view — All Lines:**

- Render every input changes group in file order, each visually separated (heading/divider) and labeled the same way.
- A toggle/button switches between "Single Line" (default) and "All Lines" mode without reloading the file.

**Both modes, for each rendered line:**

- Render header1's results then header2's results as two clearly separated tables/sections (each labeled with its own column names), subject to the "Show only datasets without changes" filter below.
- By default (`showAllRows` off), only `changed`, `new`, and `missing` entries are rendered (`unchanged` entries are filtered out). If a dataset has none of these, show a brief "no differences" line instead of an empty table.

**Row display order**, within a dataset's table, regardless of file order: all `changed` entries first, then all `new` entries, then all `missing` entries — each group keeping its own relative file order internally — and, only when "Show all rows" is on, all `unchanged` entries last. This is a deliberate grouping/reordering, not file order.

**"Show all rows" option:**

- A checkbox/toggle, off by default, applies to the whole page (both datasets, in whichever view mode is active).
- When on, `unchanged` entries are additionally rendered, appended after the changed/new/missing rows (see ordering above).
- An `unchanged` entry renders as a **single row** (Original and Updated are identical, so there's nothing to compare side by side), labeled distinctly (e.g. "—") and shown with **no highlight color** — visually muted/plain so it doesn't compete with real diffs.
- If a dataset has zero rows at all, show "No rows." instead of "No differences."
- Toggling the option re-renders the current view immediately, without reloading the file.

**"Collapse unchanged columns" option:**

- A checkbox/toggle, off by default, applies to the whole page.
- When on, for each dataset independently: any column (other than column 0, the id) that has **zero** `diffColumns` across every `changed` entry in that dataset is hidden from the table entirely — both its header cell and every row's cell for that column, across all row types (changed, new, missing, unchanged alike), for a consistent table shape.
- Column 0 (id) is always shown, collapse or not.
- The table itself shrinks to fit its visible columns (shrink-to-fit width) instead of stretching full-width, so the remaining columns stay bunched to the left and the table's right edge moves left with them, rather than leaving blank stretched space where the hidden columns used to be.
- The dataset's own caption (e.g. "Dataset 1 (id, identifier, period)") lists only the currently visible columns, computed from the same column set the table uses — a collapsed column disappears from the caption too, not just from the table.
- Toggling re-renders immediately, no reload.

**"Show only datasets without changes" option:**

- A checkbox/toggle, off by default, applies to the whole page.
- A dataset (header1 or header2, within one line) counts as having changes if it has at least one `changed`, `new`, or `missing` entry.
- When on, a dataset section is rendered **only if it has no changes** (fully clean); a dataset with changes is skipped entirely for that line (its sibling dataset in the same line may still render if it's clean).
- This filters at the dataset level, not the line level — a line can show one of its two datasets and hide the other.
- Error messages belong to the whole line, not to a specific dataset (the file format has one error block per line, after both datasets). So: if this filter hides **either** dataset in a line, that line's error toggle/section is also suppressed — even if its sibling dataset still renders. Errors only remain visible for a line where this filter hides neither dataset.
- Toggling re-renders immediately, no reload.

**Missing-row display:**

- An id present in Original but absent from Updated renders as **one row** (there's no Updated counterpart to pair it with), showing the Original row's values, with every cell in that row **struck through** (`text-decoration: line-through`) and visually marked as an error/removed state (e.g. tinted background) — distinct from the "no differences" text-warning approach used previously. No separate warning message is shown for this condition anymore.

**Row rendering, by type:**

- **Changed:** Original row then Updated row, two rows in the table, in natural column order (no side-by-side value extraction). Only the cells at `diffColumns` indexes are highlighted, in that pair's assigned color, on both rows. The "Original"/"Updated" label cells are always colored (see section 4).
- **New:** one row, the Updated values, entire row highlighted yellow.
- **Missing:** one row, the Original values, entire row struck through (see above).
- **Unchanged** (shown only with "Show all rows" on): one row, no highlight.

**Errors:**

- Not shown by default.
- Each line has a per-line control (e.g. "Show N errors") that reveals its `errors` lines as plain text when clicked, and hides them again on second click.
- This shown/hidden state is **sticky per line** — see section 5a.

**Summary (top of page):**

- Once a file with at least one input changes group is loaded, a summary line appears above the controls: total input changes groups, how many have at least one changed/new/missing entry in either dataset ("groups with changes"), and how many have none ("unchanged").
- Hidden when no file is loaded or the file has zero groups.
- Not affected by any of the view toggles (it always reflects the whole loaded file, regardless of Single/All Lines, Show all rows, Collapse columns, or Show only clean datasets).

**Acceptance criteria:**

- [ ] Loading `validation-example1.csv` with no interaction shows the Single Line view with its one line already selected and rendered: header1 showing the id=3 change (period column highlighted) and id=4 new row (yellow), header2 showing the id=1 change (code column highlighted).
- [ ] The one error line is not visible until its line's "show errors" control is used.
- [ ] Switching to All Lines mode reproduces the same content for that line as the Single Line view did.
- [ ] A dataset with zero changed/new/missing rows renders a "no differences" message rather than an empty table.
- [ ] Turning on "Show all rows" reveals the `id=1` row in header1 (and any other untouched rows) as a plain, unhighlighted single row, appearing after every changed, new, and missing row in that dataset.
- [ ] Turning "Show all rows" back off returns to the differ-only view without needing to reload the file.
- [ ] A file containing an id present in Original but not in Updated renders that id as a single struck-through row, with no separate warning message anywhere on the page.
- [ ] Turning on "Collapse unchanged columns" hides any column with zero diffs across that dataset's changed rows, while keeping column 0 (id) visible.
- [ ] Turning on "Show only datasets without changes" hides a dataset that has any changed/new/missing entry, while still showing its sibling dataset in the same line if that sibling is clean.
- [ ] When that filter hides one dataset in a line (even if the sibling dataset still renders), that line's error toggle/section is also hidden. It stays visible only for a line where the filter hides neither dataset.
- [ ] Turning on "Collapse unchanged columns" hides any column with zero diffs across that dataset's changed rows, keeps column 0 (id) visible, and the table narrows to fit the remaining columns instead of stretching full-width.
- [ ] With that toggle on, the dataset's caption text no longer lists the hidden columns — only the visible ones, matching the table.
- [ ] The top summary line's counts match a manual count of the loaded file's groups and never changes when toggling Show all rows, Collapse columns, or Show only clean datasets.

---

## 5a. Per-line setting persistence ("sticky" settings)

- The four page-wide toggles (Single/All Lines, Show all rows, Collapse unchanged columns, Show only datasets without changes) are already global state that persists automatically when switching which line is selected in Single Line view, since switching lines only changes which line's data is rendered, not these settings.
- The **per-line "show errors" state** is the one piece of UI state that is easy to lose on re-render (since each render rebuilds that line's DOM from scratch). This must be tracked separately, keyed by line index, and restored whenever that line is rendered again — whether due to switching back to it in Single Line view, or re-rendering triggered by any of the page-wide toggles above.
- This per-line state is reset (all lines back to "errors hidden") only when a **new file** is loaded, not on any toggle or view-mode change.

**Acceptance criteria:**

- [ ] Revealing line 2's errors, then switching to line 5, then switching back to line 2, shows line 2's errors still revealed.
- [ ] Revealing line 2's errors, then toggling "Show all rows", still shows line 2's errors revealed in the re-rendered view.
- [ ] Loading a new file resets all lines' error visibility to hidden.

---

## 6. Loading

- A visible drop zone plus a standard file input (`<input type="file" accept=".csv">`), either one usable.
- Loading a new file fully replaces the current view (single file at a time, per scope) and resets per-line error visibility (section 5a).
- Non-CSV or unparseable files show a plain error message, not a silent blank page.

**Acceptance criteria:**

- [ ] Dropping a `.csv` file renders its content.
- [ ] Dropping an empty file shows a "no input changes groups found" message, not a crash.
- [ ] Loading a second file replaces the first file's view entirely.

---

## 7. Explicitly out of scope (unchanged from scope doc)

No editing, no CSV export, no multi-file merge, no server component.