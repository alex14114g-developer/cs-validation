# Scope: CSV Change Validation Page

## Purpose
A single, local, self-contained HTML page for visually comparing "Original" vs
"Updated" data inside a structured CSV export, so differences and new rows can
be spotted at a glance without opening the file in a spreadsheet tool.

## File format

A CSV file contains one or more **groups**, each laid out as follows:

1. `InputLine` header row — its first column is named `InputLine`; other
   columns vary by source.
2. One **test-info row** — values under the InputLine header row. Displayed
   as-is, never parsed or compared. Used as the group's label.
3. One blank line.
4. **header1** row (column names for dataset 1), followed by header1's
   **Original** rows (zero or more).
5. Two blank lines.
6. header1's **Updated** rows (zero or more).
7. One blank line.
8. **header2** row (column names for dataset 2 — fully independent from
   header1), followed by header2's **Original** rows (zero or more).
9. Two blank lines.
10. header2's **Updated** rows (zero or more).
11. One blank line.
12. **Error message rows** (zero or more) — free-text sentences that may start
    at any column position (preceded by empty cells). Hidden by default,
    shown only on request.

The next group may or may not begin with a fresh `InputLine` header row.

Standard CSV comma delimiting and quoting (a value containing a comma is
wrapped in double quotes).

## Data model

- header1 and header2 are **two completely independent datasets** (different
  sources, different columns, unrelated row ids). Everything below applies
  separately to each.
- The **first column** of header1 (resp. header2) is the row id.
- Rows are matched between Original and Updated **by id, not by position**.
- Every Original id is guaranteed to exist in Updated. Updated may contain
  ids not present in Original (new rows); it will never drop an Original id.

## Comparison rules

- Value comparison is **case-sensitive**.
- Only **leading/trailing whitespace** is ignored; internal whitespace
  differences count as a real difference.
- For a matched id, compare Original and Updated row values **column by
  column, same index**.
- A **new row** (id only in Updated) is highlighted as a whole row in
  **yellow**.
- A **changed value** is highlighted on both the Original and the Updated
  side. Each column gets its **own highlight color, auto-assigned** from a
  fixed palette when the file loads (not user-configured).

## Page behavior

- **Local, self-contained HTML file.** No server, no network calls, nothing
  leaves the machine.
- **Loading:** drag-and-drop or a multi-file picker (standard
  `<input type="file">`). No predefined folder, no manifest file. One file
  reviewed at a time for now.
- **Default view: all groups at once**, stacked on the page, each group
  clearly separated and labeled by its test-info row values.
- **Alternate view: single group.** A selector lists every group by its full
  test-info row (all columns, e.g. "NULL, 1") — not by header1/header2 row
  ids. Picking one shows just that group.
- In both views, **only rows that differ are shown** (changed rows and new
  rows). Values appear in their normal row position — not pulled out
  side-by-side — with the differing cells highlighted.
- **Error messages are hidden by default**, with a way to reveal them per
  group on request.
- No summary/count view is needed at this stage.

## Out of scope (for this iteration)

- Editing or correcting values on the page.
- Exporting results back to CSV.
- Loading more than one file at a time.
- Any server-side or network component.
- Deleted-row detection (Updated never drops an Original id, so this case
  does not occur).

## Reference sample

`validation-example1.csv` (provided) is a verified real-world example of one
complete group and is the ground truth for the exact file-layout parsing
rules above.

## Next step

Proceed to **/architect** to turn this into a detailed spec per component
(CSV parser, group/dataset model, diff engine, color assignment, rendering/
view modes) with concrete acceptance criteria.
