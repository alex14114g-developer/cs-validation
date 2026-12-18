# Scope: Cornerstone Changes Review

## Purpose

A single, self-contained HTML page for visually comparing "Original" vs "Updated" data inside a structured CSV export, so differences and new rows can be spotted at a glance without opening the file in a spreadsheet tool. Displayed on the page as **"Cornerstone Changes Review"**.

## Terminology

Each structural unit in the file (one `InputLine` header + test-info row + header1 pair + header2 pair + error lines) is called an **input changes group**. In the UI, each one is shown with the short label **"Line N"** (e.g. "Line 1: employee id: 1").

## File format

A CSV file contains one or more **input changes groups**, each laid out as follows:

1. `InputLine` header row — its first column is named `InputLine`; other columns vary by source.
2. One **test-info row** — values under the InputLine header row. Displayed as-is, never parsed or compared. Used (minus the InputLine column itself) as the group's "Line N" label. A column whose name is a genuinely empty string is also omitted from the label.
3. One blank line.
4. **header1** row (column names for dataset 1), followed by header1's **Original** rows (zero or more).
5. Two blank lines.
6. header1's **Updated** rows (zero or more).
7. One blank line.
8. **header2** row (column names for dataset 2) and its Original/Updated pair, laid out exactly like header1's — **but dataset 2 is optional**. Some groups have only dataset 1. There's no explicit marker for "no dataset 2"; the page figures it out from the id-column rule below (if the next row doesn't look like a dataset header, there's no dataset 2 in this group).
9. **Error message rows** (zero or more) — free-text sentences that may start at any column position (preceded by empty cells). Hidden by default, shown only on request, per group.

The next input changes group may or may not begin with a fresh `InputLine` header row, and may or may not be separated from the previous group by the "expected" number of blank lines — the parser identifies a new group by the `InputLine` marker itself, not by blank-line counting, so it isn't thrown off by extra, missing, or miscounted blank lines around a group boundary.

Standard CSV comma delimiting and quoting (a value containing a comma is wrapped in double quotes).

**The id column** — the first column of header1, and of header2 when present — isn't required to be named literally "id". Any column name ending in "id", case-insensitively (`id`, `ID`, `employee id`, `CustomerID`, ...) qualifies. This is also how the page tells a real dataset-2 header apart from an error line or the next group's header: if the candidate row's first column doesn't look like an id column, it isn't treated as dataset 2's header.

## Data model

- header1 and header2 are **two completely independent datasets** (different sources, different columns, unrelated row ids). Everything below applies separately to each. **Dataset 2 isn't always present** — a group may have only dataset 1, in which case nothing related to dataset 2 is shown for that group (no caption, no empty-state message — it simply isn't there).
- The **first column** of header1 (resp. header2) is the row id. Its name only needs to end in "id" (case-insensitive), optionally followed by a number (`id`, `CustomerID`, `id1`, `custid_2`, ...) — it doesn't have to be literally "id".
- Rows are matched between Original and Updated **by id, not by position**. **Duplicate ids within one dataset are supported**: if the same id appears on more than one row, each Original row is paired with exactly one Updated row (preferring an exact match first, so an unchanged pair doesn't get mismatched into looking like a false change), rather than silently collapsing to only the last row with that id.
- Every Original id is expected to exist in Updated. Updated may also contain ids not present in Original (new rows). If an Original id turns out to be missing from Updated anyway, the page still displays it rather than erroring out — see "Missing rows" below.

## Comparison rules

- Value comparison is **case-sensitive**.
- Only **leading/trailing whitespace** is ignored; internal whitespace differences count as a real difference.
- For a matched id, compare Original and Updated row values **column by column, same index**.
- A **new row** (id only in Updated) is highlighted as a whole row in **yellow**.
- A **changed value** is highlighted on both the Original and the Updated side. Each Original/Updated pair (one id) gets **one color**, auto- assigned from a fixed palette based on the row's id — every differing cell in that pair uses that single color, and the "Original"/"Updated" row labels are always colored too, whether or not that exact row has a diff (not user-configured).
- **Missing rows:** an id present in Original but absent from Updated is shown as a single row with all its values **struck through**, instead of a text warning message.

## Page behavior

- **Self-contained HTML page**, published as a Claude Artifact. No server, no network calls from the page itself — nothing in the loaded CSV leaves the browser.
- **Loading:** drag-and-drop or a multi-file picker (standard `<input type="file">`). No predefined folder, no manifest file. One file reviewed at a time for now.
- **The controls bar (view toggle, line selector, and all checkboxes) stays pinned to the top of the page while scrolling** through a long All Lines view or a long single line, instead of scrolling out of view. It's laid out on two rows — the view toggle and line selector on one, the checkboxes on the other — so it stays readable rather than one long wrapping line.
- **Default view: Single Line.** A selector lists every input changes group by its test-info row values, excluding the `InputLine` column itself (e.g. "employee id: 1", not "InputLine: NULL, employee id: 1"). Picking one shows just that group, labeled "Line N".
- **Alternate view: All Lines**, stacked on the page, each clearly separated and labeled the same way.
- **Row display order**: changed rows first, then new rows, then missing rows — each kept in its own relative order — and, only when unchanged rows are shown (see below), they're appended last.
- **"Hide unchanged rows"** (checked by default): when checked, only rows that differ are shown (changed, new, and missing rows). Unchecking it also shows unchanged rows (Original and Updated match exactly) as a plain Original/Updated pair with no highlight, matching the row rhythm of a changed pair.
- **"Hide unchanged columns"** (checked by default): when checked, hides any column (other than the id column) that has no differences anywhere in that dataset, so only columns that actually changed are shown. The table narrows to fit the remaining columns rather than stretching full-width, and a hidden column also disappears from the dataset's caption text. Crucially, toggling this never changes the width of a column that stays visible — tables always size to their own content, in both states, so nothing resizes, only the hidden columns' space disappears. Each dataset's own columns are entirely its own — a column from one table is never fabricated into a different table just because that other table has it. This also covers a common CSV-export quirk: if a dataset's header row was padded with extra trailing empty fields (so it looks as wide as a different, larger dataset in the same file), those trailing blank-named columns are trimmed off rather than shown as bogus empty columns.
- A dataset with many columns scrolls horizontally within its own table rather than squeezing its column headers until the text breaks into one character per line.
- **"Show no changes only"** (unchecked by default): filters to show just the clean (no changes), non-empty dataset(s) within each line, hiding any dataset that has at least one change or that's simply empty. If this leaves a line with nothing to show at all (no dataset, no errors), the whole line is omitted rather than showing a bare heading. A line can end up showing only one of its two datasets if the other has changes (a line with no dataset 2 at all is unaffected — it just shows dataset 1 as usual). Since error messages belong to the whole line rather than one dataset, hiding either dataset this way also hides that line's errors. Because every dataset shown under this filter is, by definition, entirely unchanged, checking it also disables "Hide unchanged rows" and "Hide unchanged columns" (forcing both off while it's active) — otherwise there'd be nothing left to show. Each is restored to its prior state when this filter is turned back off.
- **"Show errors only"** (unchecked by default): filters to show just the lines that have at least one error message — in both Single Line (the line selector only lists matching lines) and All Lines (only matching lines are rendered) views.
- **A summary line at the top of the page** reports the total number of input changes groups versus how many have at least one change, plus the total number of error messages and how many lines they're spread across, once a file is loaded. This summary always reflects the whole loaded file and is unaffected by any of the toggles above.
- **Error messages are hidden by default**, with a per-line control to reveal them. This shown/hidden state stays as you left it ("sticky") when switching between lines or toggling any of the view options above — it only resets when a new file is loaded.

## Out of scope (for this iteration)

- Editing or correcting values on the page.
- Exporting results back to CSV.
- Loading more than one file at a time.
- Any server-side or network component.
- Treating a missing row as an intentional "deletion" workflow (e.g. no dedicated delete-review controls) — it's simply displayed, struck through, alongside the other differences.

## Reference sample

`validation-example1.csv` (provided) is a verified real-world example of one complete input changes group and is the ground truth for the exact file-layout parsing rules above.

## Next step

Proceed to **/architect** to turn this into a detailed spec per component (CSV parser, group/dataset model, diff engine, color assignment, rendering/ view modes) with concrete acceptance criteria.