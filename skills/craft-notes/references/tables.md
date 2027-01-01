# Edit tables

Read the table first: `blocks get TABLE --format json`. It shows the cell text as Markdown, plus `tableFormatting` for colors, widths and headers.

**Two ways of counting.** `tableFormatting` counts rows and columns from 1, and row 1 is the header. Cell references such as `rows[1][0]` count from 0, and row 0 is the header. So B2 is row 2, column 2 in the first and `rows[1][1]` in the second.

## Choose the smallest edit

**Change words that appear once in the table.** This keeps bold, links, highlights, colors and widths:

```
blocks get TABLE --depth 0; blocks update --id @1.block.id --markdown @1.block.markdown.replace("old words","new words")
```

`replace` changes the first match only. For a number or short word, include the neighboring cells: `.replace("| 1 | 5 |","| 8 | 5 |")`. If nothing matches, Craft still answers "Updated block", so read the table again.

**Change one cell.** The new text replaces the cell, so retype any markup it should keep:

```
blocks get TABLE --format json; blocks update --id @1.data[0].rows[2][0].blockId --markdown '<highlight color="yellow">Camera bag</highlight>'
```

- Do not build the new text from `.value`. It is plain text, so the cell silently loses its bold, links and highlights.
- `blockId` works as the target of an update or add, not in `blocks get`.

**Add a row at the end:**

```
blocks get TABLE --depth 0; blocks update --id @1.block.id --markdown @1.block.markdown.append("\n| Lens | 2 | 7 | =B5*C5 |")
```

**Insert, remove or reorder rows:** send the whole table as Markdown, including unchanged rows and their markup. Then fix two things Craft does not move for you:

- **Cell colors stay in position.** After removing a row, a color meant for "Bag" ends up on the row that took its place. Clear and reapply the affected cells.
- **Formulas are not renumbered.** `=B4*C4` stays as written when its row moves to row 3. Update the references.

## Colors, widths and headers

Send formatting on its own. An update that has both `tableFormatting` and `markdown` is rejected. Properties you leave out are kept.

```
blocks update --id TABLE --json {"tableFormatting":{"headerRow":true,"headerColumn":false,"alternatingRowColor":"#F0F0F0 #2A2A2E","cells":[{"row":2,"column":2,"backgroundColor":"#FFF2B2 #5A4A00"}],"columns":[{"column":1,"width":"50%"}]}}
```

- Give colors as a light and dark pair. One value is used in both modes, so a pale fill can make text hard to read in dark mode.
- `null` clears a cell color, the striping or a column width.
- A cell color shows on top of striping.
- A new table can include `tableFormatting` from the start. Set `"headerRow":true` there, because it is off if you leave it out.

## Formulas

Write them straight into a cell: `=SUM(B2:B4)` or `=B2*C2`. Row 1 is the header. Reading the table returns the formula, not its result, so do not report a calculated value as if Craft had confirmed it.

## Cells that open as pages

A cell can hold its own content. If any cell does, whole-table edits and all formatting changes fail with "Table contains cells with nested content (read-only)". The table's Markdown does not show which cell it is. Editing one cell at a time still works. Do not remove the nested content to get around this; tell the user what could not be applied.

To add content inside a cell: `blocks get TABLE --format json; blocks add --id @1.data[0].rows[1][0].blockId --markdown "Note"`. Warn the user first that the table's colors and widths can no longer be changed this way afterwards.

## Quoting

A highlight contains double quotes, so wrap the Markdown in single quotes. Inside double quotes the command fails with "Table cell contains non-inline content".
