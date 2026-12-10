# Scope: Cornerstone Changes Review

## Purpose

A single, self-contained HTML page for visually comparing "Original" vs "Updated" data inside a structured CSV export, so differences and new rows can be spotted at a glance without opening the file in a spreadsheet tool. Displayed on the page as **"Cornerstone Changes Review"**.

## Terminology

Each structural unit in the file (one `InputLine` header + test-info row + header1 pair + header2 pair + error lines) is called an **input changes group**. In the UI, each one is shown with the short label **"Line N"** (e.g. "Line 1: employee id: 1").

## File format

A CSV file contains one or more **input changes groups**, each laid out as follows:

1. `InputLine` header row — its first column is named `InputLine`; other columns vary by source.
2. One **test-info row** — values under the InputLine header row. Displayed as-is, never parsed or compared. Used (minus the InputLine column itself) as the group's "Line N" label.
3. One blank line.
4. **header1** row (column names for dataset 1), followed by header1's **Original** rows (zero or more).
5. Two blank lines.
6. header1's **Updated** rows (zero or more).
7. One blank line.
8. **header2** row (column names for dataset 2 — fully independent from header1), followed by header2's **Original** rows (zero or more).
9. Two blank lines.
10. header2's **Updated** rows (zero or more).
11. One blank line.
12. **Error message rows** (zero or more) — free-text sentences that may start at any column position (preceded by empty cells). Hidden by default, shown only on request, per group.

The next input changes group may or may not begin with a fresh `InputLine` header row.

Standard CSV comma delimiting and quoting (a value containing a comma is wrapped in double quotes).

## Data model

- header1 and header2 are **two completely independent datasets** (different sources, different columns, unrelated row ids). Everything below applies separately to each.
- The **first column** of header1 (resp. header2) is the row id.
- Rows are matched between Original and Updated **by id, not by position**.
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
- **Default view: Single Line.** A selector lists every input changes group by its test-info row values, excluding the `InputLine` column itself (e.g. "employee id: 1", not "InputLine: NULL, employee id: 1"). Picking one shows just that group, labeled "Line N".
- **Alternate view: All Lines**, stacked on the page, each clearly separated and labeled the same way.
- In both views, **only rows that differ are shown by default** (changed, new, and missing rows). Values appear in their normal row position — not pulled out side-by-side — with the differing cells highlighted.
- **Row display order**: changed rows first, then new rows, then missing rows — each kept in its own relative order — and, only when "Show all rows" is on, unchanged rows appended last.
- A **"Show all rows" option** additionally shows unchanged rows (Original and Updated match exactly), shown plainly with no highlight. Off by default.
- A **"Collapse unchanged columns" option** hides any column (other than the id column) that has no differences anywhere in that dataset, so only columns that actually changed are shown. The table narrows to fit the remaining columns rather than stretching full-width with blank space. Off by default.
- A **"Show only datasets without changes" option** filters to show just the clean (no changes) dataset(s) within each line, hiding any dataset that has at least one change. A line can end up showing only one of its two datasets if the other has changes. Since error messages belong to the whole line rather than one dataset, hiding either dataset this way also hides that line's errors. Off by default.
- **A summary line at the top of the page** reports the total number of input changes groups versus how many have at least one change, once a file is loaded.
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