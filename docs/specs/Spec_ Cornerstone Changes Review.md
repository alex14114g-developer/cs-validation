# Spec: Cornerstone Changes Review

Implements the scope in `docs/scope/Scope_ Cornerstone Changes Review.md`. The page is `Cornerstone Changes Review.html`, a self-contained `.html` file with inline CSS and JavaScript, no build step, and no network calls. Displayed page title: **"Cornerstone Changes Review"**.

Each structural unit parsed from the file (InputLine header + test-info + header1 pair + header2 pair + errors) is called an **input changes group** throughout this spec and the scope doc. In the UI, each one is labeled with the short prefix **"Line N"** (e.g. "Line 1: employee id: 1") rather than spelling out "input changes group" every time.

---

## 1. CSV parsing

**Input:** raw file text (UTF-8), from drag-and-drop or `<input type="file">`.

**Rules:**

- Parse with a proper CSV reader (handles double-quoted fields, embedded commas inside quotes, and `""` as an escaped quote). Never split on a bare comma.
- Split the file into lines first, preserving **blank lines** (a line with zero characters after removing a trailing `\r`), since blank-line count is structurally meaningful.
- A line consisting only of commas with empty fields (e.g. `,,`) counts as a **structural blank line** for group/section detection, since the sample file uses this form.
- The start of the **next** input changes group (a line whose first column is exactly `InputLine`) is recognized independently of blank-line counts. Any data-row-consuming step stops immediately on such a line, even where the expected blank line(s) before it are missing, extra, or otherwise don't match the pattern in section 2 â€” the `InputLine` marker itself is the authoritative boundary, blank-line counting is secondary structure used only within a well-formed group.

**Acceptance criteria:**

- [ ] A field containing a comma inside double quotes is read as one value, not split.
- [ ] A doubled quote `""` inside a quoted field decodes to a single `"`.
- [ ] Leading/trailing blank lines at the very start/end of the file don't crash the parser.
- [ ] Parsing `../TestsInput/appointments-single-group.csv` produces exactly one input changes group with the structure in section 2.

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
  header2Present: boolean          // false when this group has no dataset 2 at all
  errors: string[]                // raw error lines, unparsed beyond CSV split
}
Row = string[]                    // raw cell values for one data row
```

**The first column of header1 and of header2** (when present) is used as the row id for that dataset. Names ending in "id", optionally followed by a number, are recognized directly. A header1 name outside that pattern produces a warning but parsing continues. Dataset 2 is recognized by the same name rule; a candidate that does not match is treated as an error line or the next group.

**Dataset 2 is optional.** Some input changes groups have only header1, with no header2 block. After header1 finishes, the next nonblank candidate is header2 only when its first column name ends in "id", optionally followed by a number. Otherwise, leave header2 absent and handle the candidate as an error line or the start of the next group.

**State machine per input changes group**, consuming lines in order:

1. Expect a header row whose first column is exactly `InputLine`. This both ends scanning for a new group and starts it.
2. Next line â†’ `testInfo`.
3. Expect exactly 1 blank line.
4. Next non-blank line â†’ `header1.columns`. Validate its first column name per the id-column rule above (warn, don't fail, if it doesn't match).
5. Consume data rows into `header1.original` until a blank line **or** the start of the next group is hit.
6. If not already at the next group's header: expect a **second consecutive** blank line (confirms this is the Originalâ†’Updated transition, not a group boundary), then consume data rows into `header1.updated` the same way, then expect exactly 1 blank line.
7. **Header2 detection:** if the next line is nonblank, is not the start of the next group, and its first column name ends in "id", optionally followed by a number, treat it as `header2.columns` and parse its Original/Updated pair. Otherwise, leave header2 absent and do not consume that line here.
8. Consume any remaining lines as `errors` **until** either EOF or a line whose first column is `InputLine` (start of the next group) â€” skipping any blank lines along the way.

**Acceptance criteria:**

- [ ] A file with a single input changes group matching `../TestsInput/appointments-single-group.csv` parses into one `Group` with `header2Present === true`, `header1.original.length === 2`, `header1.updated.length === 3`, `header2.original.length === 1`, `header2.updated.length === 1`, `errors.length === 1`, and zero warnings.
- [ ] A file with two input changes groups back-to-back (second group starting immediately with a new `InputLine` header, no gap) parses into two `Group` objects, even when the group boundary isn't preceded by the "expected" number of blank lines.
- [ ] Zero Original rows and/or zero Updated rows for a header block is valid (empty array, not an error).
- [ ] A header block consuming a single blank line (not double) before its Updated rows is caught as a malformed-group warning, not a silent misparse.
- [ ] A group whose header1 block is immediately followed by the next group's `InputLine` row (no header2, no errors, no blank line at all) parses correctly: `header2Present === false`, `errors.length === 0`, and the next group starts at the right line.
- [ ] A group with a real header2 block, whose id column is named something other than literally "id" (e.g. `CustomerID`), is correctly detected as present and parsed.
- [ ] A Dataset 2 header with a first column such as `id1`, `id 2`, or `CustomerID3` is recognized as a table, not an error row.
- [ ] A first-column header such as `id1`, `id 2`, or `CustomerID3` is recognized as an id column.
- [ ] A header1 dataset whose first column name is outside the id pattern (for example, `name`) still parses, uses that column as the id, and produces a warning naming the column.
- [ ] If duplicate ids have one unchanged row and one changed row, the exact row match remains `unchanged` and is not lost behind the changed duplicate.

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

`entries` preserves Updated row order, with one entry for each row. Original rows that remain unmatched are appended as `missing` entries in Original file order. Duplicate rows are not collapsed.

**Algorithm:**

1. Build buckets of Original rows keyed by trimmed `row[0]` (id), preserving every row and its file order.
2. Match the Updated rows **in file order**, using two passes:
   - First, pair each Updated row with an unmatched Original row with the same id and equal trimmed cell values. This exact-match pass preserves unchanged duplicates, even when other rows with that id changed.
   - Then, pair each remaining Updated row with the first unmatched Original row with the same id and compare its values. If none remains, append a `new` entry.
3. **Value compare**, per column index, Original vs Updated:
   - Trim leading/trailing whitespace from both values before comparing.
   - Compare the trimmed values **case-sensitively**, exact string match.
   - If not equal â†’ record this column index in `diffColumns`.
   - Zero `diffColumns` â†’ `unchanged` entry; one or more â†’ `changed` entry.
4. Append every unmatched Original row as a `missing` entry, preserving Original file order.

**Acceptance criteria:**

- [ ] Given header1 from the sample (`id=1,2,3` unchanged; `id=3,5,""` vs `id=3,5,7`; new `id=4,5,""`), entries include `{type: "unchanged", id: "1"}`, `{type: "changed", id: "3", diffColumns: [2]}`, and `{type: "new", id: "4"}`.
- [ ] Given header2 from the sample (`id=1,22,2026-01-01` vs `id=1,23,2026-01-01`), entries include `{type: "changed", id: "1", diffColumns: [1]}`.
- [ ] If Original and Updated each contain two identical rows with the same id, the diff contains two separate `unchanged` entries, even if their order differs.
- [ ] A value differing only in leading/trailing spaces (`"5"` vs `" 5 "`) produces **no** diff (`unchanged`, not `changed`).
- [ ] A value differing only in case (`"Apple"` vs `"apple"`) **does** produce a diff.
- [ ] An Original id missing from Updated produces a `missing` entry with that id's `originalRow`, not an exception and not a text warning.

---

## 4. Color assignment

- Each **Original/Updated pair** (one id's changed row) is assigned a **single color**, drawn from a fixed palette via a deterministic hash of the row id. Every differing cell within that pair â€” on both the Original and Updated side, whichever columns differ â€” uses that one color.
- Two different ids are visually distinguishable from each other, but all diffs belonging to the *same* id share one color.
- The **"Original" and "Updated" row-label cells themselves are always colored** with the pair's color, unconditionally.
- Assignment is **deterministic** â€” the same id always produces the same color while the file is loaded.
- Column 0 (the id column) is never colored.
- Palette must be colorblind-considerate; use a qualitative palette (e.g. Okabe-Ito or similar) with at least 6 distinct colors before repeating.
- New-row highlight (yellow) and missing-row styling (strikethrough) are reserved and never reused as a diff color.

**Acceptance criteria:**

- [ ] Re-rendering the same loaded file twice assigns identical colors to the same id.
- [ ] Within one changed pair, every differing cell is the same color.
- [ ] The "Original" and "Updated" label cells are colored even without a diff in that specific column.
- [ ] The yellow used for new rows does not appear in the diff palette.

---

## 5. Rendering / view modes

Each input changes group is labeled **"Line N"** in the UI, using its `testInfo` row values paired with the `inputLineHeader` column names (e.g. `employee id: 1`). The `InputLine` column itself is omitted from this label, as is any column whose name is a genuinely empty string (it must not be given a fallback name like "col3" and shown anyway â€” only a column truly missing from the header array, i.e. beyond its length, gets a fallback name).

**The controls bar is sticky**, pinned to the top of the viewport (`position: sticky; top: 0`) with an opaque background, so it stays visible while scrolling through a long All Lines view or a long single line. The view toggle and line selector are on the first row; all four checkbox controls are on the second row and may wrap on narrow screens.

**Default view â€” Single Line:**

- A `<select>` listing every input changes group that currently passes the "Show errors only" filter (section below), by its "Line N: ..." label.
- On file load, the select is populated and the first matching line is rendered automatically.
- Selecting a different option re-renders just that line.

**Alternate view â€” All Lines:**

- Renders every input changes group that currently passes the "Show errors only" filter, in file order, each visually separated and labeled the same way.
- A toggle/button switches between "Single Line" (default) and "All Lines" mode without reloading the file.

**Both modes, for each rendered line:**

- Render header1's results then, **only if `header2Present` is true for that group**, header2's results as a second, clearly separated table/ section â€” subject to the "Show no changes only" filter below. When a group has no dataset 2 at all, nothing is rendered for it: no caption, no "no differences" placeholder, no empty table. This is distinct from a dataset 2 that exists but happens to have zero rows, which still renders its caption and an appropriate empty-state message.
- `changed`, `new`, and `missing` entries are always candidates for display; `unchanged` entries are additionally included only when "Hide unchanged rows" is off (see below). If a dataset has nothing to show under the current settings, show a brief message instead of an empty table ("No differences." when hiding unchanged rows and the dataset is fully clean; "No rows." when not hiding unchanged rows and the dataset is entirely empty).

**Row display order**, within a dataset's table: all `changed` entries first, then all `new` entries, then all `missing` entries â€” each group keeping its own relative file order internally â€” and, only when unchanged rows are shown, all `unchanged` entries last. This is a deliberate grouping/reordering, not file order.

**"Hide unchanged rows" checkbox â€” checked by default:**

- Applies to the whole page (both datasets, in whichever view mode is active).
- **Checked (default):** only `changed`, `new`, and `missing` entries are rendered; `unchanged` entries are excluded.
- **Unchecked:** `unchanged` entries are additionally rendered last as two plain rows each, Original followed by Updated, with no highlight.
- Toggling re-renders the current view immediately, no reload.
- **Disabled automatically while "Show no changes only" is checked** â€” see that checkbox's entry below for why, and what happens to this checkbox's state while disabled.

**"Hide unchanged columns" checkbox â€” checked by default:**

- Applies to the whole page.
- **Checked (default):** for each dataset independently, any column (other than column 0, the id) that has **zero** `diffColumns` across every `changed` entry in that dataset is hidden entirely â€” header cell and every row's cell for that column, across all row types, for a consistent table shape. Column 0 (id) is always shown regardless.
- **Unchecked:** every column is shown.
- Every table always sizes to fit its own content (never stretched to fill the page), in both states. This means toggling this checkbox never changes the on-screen width of a column that remains visible â€” removing a column only removes that column and moves the table's right edge left with it, without resizing any surviving column.
- The dataset's own caption (e.g. "Dataset 1 (id, period)") lists only the currently visible columns, computed from the same column set the table uses â€” a hidden column disappears from the caption too, not just the table.
- Toggling re-renders immediately, no reload.
- **Disabled automatically while "Show no changes only" is checked** â€” see that checkbox's entry below.

**"Show no changes only" checkbox â€” unchecked by default:**

- Applies to the whole page.
- A dataset (header1 or header2, within one line) counts as having changes if it has at least one `changed`, `new`, or `missing` entry. A group with no dataset 2 at all (`header2Present: false`) is treated as vacuously clean for header2's purposes â€” it never counts as "hidden because of changes", since there's nothing there to hide or show either way.
- **Checked:** a dataset section is rendered only if it has no changes (fully clean); a dataset with changes is skipped entirely for that line (its sibling dataset in the same line may still render if it's clean). A clean dataset with no rows in either Original or Updated is omitted in this mode. If a group has no visible datasets and no visible errors, omit the group too. If no groups remain visible, show "No lines match the current filters.".
- This filters at the dataset level, not the line level â€” a line can show one of its two datasets and hide the other.
- Error messages belong to the whole line, not to a specific dataset (the file format has one error block per line, after both datasets). So: if this filter hides **either** dataset in a line, that line's error toggle/section is also suppressed â€” even if its sibling dataset still renders. Errors remain visible only for a line where this filter hides neither dataset.
- **Checking this checkbox also disables "Hide unchanged rows" and "Hide unchanged columns"**, forcing both off for as long as it's checked. The reasoning: every dataset still shown under this filter is, by definition, entirely unchanged rows and columns â€” so hiding "unchanged" rows/columns would hide everything there is to look at, defeating the point of this view. Each checkbox's previous checked state is remembered and restored automatically when "Show no changes only" is unchecked again; the user's choice isn't lost, just temporarily overridden while it would be counterproductive.
- Toggling re-renders immediately, no reload.

**"Show errors only" checkbox â€” unchecked by default:**

- Applies to the whole page, in both view modes.
- **Checked:** only lines with at least one error message (`errors.length > 0`) are considered â€” in All Lines, only those lines render; in Single Line, the line selector `<select>` only lists those lines.
- If the currently selected line in Single Line mode no longer matches the filter when it's toggled on, selection falls back to the first matching line. If toggled while already showing a matching line, that line's selection is preserved.
- If no lines match (in either view mode), show "No lines match the current filters." instead of a blank area. This is distinct from "No input changes groups found in this file.", which is reserved for a file that produced zero groups at all.
- This filter does not affect the top summary line, which always reflects the whole loaded file.
- Toggling re-renders immediately, no reload.

**Missing-row display:**

- An id present in Original but absent from Updated renders as one row, showing the Original row's values, with every cell **struck through** (`text-decoration: line-through`) and visually marked as an error/removed state (tinted background). No separate warning message is shown.

**Row rendering, by type:**

- **Changed:** Original row then Updated row, two rows, natural column order. Only `diffColumns` cells are highlighted, in that pair's color, on both rows. The "Original"/"Updated" label cells are always colored.
- **New:** one row, Updated values, entire row highlighted yellow.
- **Missing:** one row, Original values, entire row struck through.
- **Unchanged** (shown only when "Hide unchanged rows" is off): two plain rows, Original followed by Updated, with no highlight.

**Errors:**

- Not shown by default.
- Each line has a per-line control ("Show N errors") that reveals its `errors` lines as plain text when clicked, and hides them again on second click â€” unless suppressed by "Show no changes only" (see above).
- This shown/hidden state is sticky per line â€” see section 5a.

**Summary (top of page):**

- Once a file with at least one input changes group is loaded, a summary line appears above the controls with two parts:
  1. Total input changes groups, how many have at least one changed/new/missing entry in either dataset ("with changes"), and how many have none ("unchanged").
  2. Total number of individual error messages across the whole file, and how many lines they're spread across (omitted if there are zero errors).
- Hidden when no file is loaded or the file has zero groups.
- Not affected by any of the view/filter toggles â€” it always reflects the whole loaded file regardless of view mode or any checkbox state.

**Acceptance criteria:**

- [ ] Loading `../TestsInput/appointments-single-group.csv` with no interaction shows the Single Line view with its one line already selected and rendered, with both default checkboxes ("Hide unchanged rows", "Hide unchanged columns") checked: header1 shows only `id` and `period` columns (not `identifier`), with the id=3 change and id=4 new row; header2 shows only `id` and `code` columns (not `date`), with the id=1 change. The unchanged id=1 row in header1 does not appear.
- [ ] With "Hide unchanged rows" unchecked, every unchanged match renders separate Original and Updated rows. Duplicate unchanged matches render as separate pairs. "Show no changes only" displays both rows for each match.
- [ ] The view toggle and line selector appear in the first controls row, with all four checkbox controls in the second row; checkbox controls may wrap on narrow screens.
- [ ] Unchecking "Hide unchanged rows" reveals header1 id=1 as plain Original and Updated rows, appearing after the changed/new/missing rows.
- [ ] Unchecking "Hide unchanged columns" restores the `identifier` and `date` columns to both the tables and their captions.
- [ ] Toggling "Hide unchanged columns" on and off does not change the pixel width of the `id` column (or any other column that stays visible throughout).
- [ ] Checking "Show no changes only" hides both of this sample's datasets (both have changes) and its one error; since the group has nothing left to display, it is omitted and the no match message appears.
- [ ] With "Show no changes only" active, a fully clean dataset with zero rows is omitted. A group with no visible datasets or errors is omitted, and the no match message appears if no groups remain.
- [ ] Checking "Show no changes only" also disables "Hide unchanged rows" and "Hide unchanged columns" (greyed out, unclickable) and forces both unchecked while it's active; unchecking "Show no changes only" re-enables them and restores whatever they were set to beforehand.
- [ ] Checking "Show errors only" with this sample (which has one error) keeps the one line visible; a hypothetical second line with zero errors would be excluded from both views under this filter.
- [ ] The top summary line reports 1 error across 1 line for this sample, and this figure does not change when any of the five checkboxes are toggled.
- [ ] A group with no dataset 2 (`header2Present: false`) renders only its Dataset 1 section â€” no "Dataset 2" caption, no placeholder message, nothing â€” in both view modes and regardless of any checkbox state.
- [ ] Removing the normally-expected blank line (or adding an extra one) immediately before the next group's `InputLine` row still produces correct parsing: the current group ends cleanly (whatever it had so far) and the next group starts at the right place, with a parser warning noting the mismatch rather than a misparse or crash.

---

## 5a. Per-line setting persistence ("sticky" settings)

- The page-wide toggles (Single/All Lines, Hide unchanged rows, Hide unchanged columns, Show no changes only, Show errors only) are global state that persists automatically across re-renders and when switching which line is selected.
- The **per-line "show errors" state** is tracked separately, keyed by line index, and restored whenever that line is rendered again â€” whether due to switching back to it in Single Line view, or re-rendering triggered by any toggle above.
- This per-line state resets (all lines back to "errors hidden") only when a **new file** is loaded.

**Acceptance criteria:**

- [ ] Revealing line 2's errors, then switching to line 5, then switching back to line 2, shows line 2's errors still revealed.
- [ ] Revealing line 2's errors, then toggling any other checkbox, still shows line 2's errors revealed in the re-rendered view.
- [ ] Loading a new file resets all lines' error visibility to hidden.

---

## 6. Loading

- A visible drop zone plus a standard file input (`<input type="file" accept=".csv">`), either one usable.
- Loading a new file fully replaces the current view (single file at a time) and resets per-line error visibility (section 5a). The four checkbox settings are **not** reset by a new file load â€” they carry over.
- Non-CSV or unparseable files show a plain error message, not a silent blank page.

**Acceptance criteria:**

- [ ] Dropping a `.csv` file renders its content.
- [ ] Dropping an empty file shows a "no input changes groups found" message, not a crash.
- [ ] Loading a second file replaces the first file's view entirely.
- [ ] If "Show errors only" was checked before loading a new file, it remains checked and applies to the new file too.

---

## 7. Explicitly out of scope (unchanged from scope doc)

No editing, no CSV export, no multi-file merge, no server component.
