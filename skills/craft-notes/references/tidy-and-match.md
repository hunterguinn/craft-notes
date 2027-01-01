# Tidy a document, or match another one

Both jobs change formatting only. The words, links, tasks and order of blocks stay as they are.

## Ground rules

- **Change properties, not text.** An update without `markdown` keeps bold, links, highlights, list style, indentation and completed tasks.
- **Show the plan first.** Changes reach many blocks and there is no single undo. List what will change, in the user's terms, and wait for a yes. Skip this only if the user already said to go ahead.
- **Keep the original values.** Save the JSON from the first read. It is what you restore from if the user changes their mind.
- **Leave nested pages and cards alone** unless the user includes them. Mention that they were skipped.
- **Never delete blocks as part of a tidy.** Offer to remove empty lines or doubled separators separately.

## Tidy

1. Read everything: `blocks get PAGE --depth -1 --format json`, following `--cursor` on long pages.
2. Find the document's own habits. Use the most common choice as the standard instead of inventing a new look.

   | Look for | Usual fix |
   |---|---|
   | Headings of the same rank in different styles | One `textStyle` per rank, with no skipped levels |
   | A whole line in bold acting as a heading | Ask, or list it in the plan: remove the bold and set a real `textStyle` |
   | Mixed `font` values | The most common one; `"system"` clears it |
   | One heading or paragraph aligned differently | Match its peers |
   | Boxes with the same job in different colors | One `color` and `colorDark` pair |
   | Different separator weights | One `lineStyle` |
   | Stray text color | See below |

3. Leave anything that looks deliberate: highlights, a single colored warning, red for overdue, code in `mono`. If unsure, put it in the plan as a question.
4. Show the plan and wait.
5. Send the changes as one array:

   ```
   blocks update --json [{"id":"ID1","textStyle":"h2","font":"system"},{"id":"ID2","textAlignment":"left"},{"id":"ID3","lineStyle":"light"}]
   ```

   A bold line becoming a heading is the one case that needs text: `{"id":"ID","markdown":"Timeline","textStyle":"h2"}`.

6. Read the page again. Compare the text and inline markup with the first read; only the planned properties should differ.

**Stray text color.** A block color cannot be cleared, so set it to match the surrounding text. If the page has `styling.textColor`, use that pair: the first value as `color`, the second as `colorDark`. Otherwise use `"color":"#000000","colorDark":"#FFFFFF"`. Say that this matches the default look but does not remove the color, so it will not follow a later change of page text color.

**Undo.** Send the saved values back the same way. Two gaps: a property that was missing needs its clearing value (`"system"`, `"body"`, `"left"`), and a block that had no color cannot go back to having none.

## Match another document

1. Read both: the source with `--depth -1 --format json`, and the target the same way. If either title matches several documents, ask which one.
2. Work out the source's pattern for each kind of block: headings by rank, body, Focus, Block, captions and separators. Note `textStyle`, `font`, `textAlignment`, `color` with `colorDark`, and `lineStyle`. If the source is inconsistent, use the most common version.
3. Show the plan and wait.
4. Copy the page style. Take only these keys from the source's `styling`, with their values exactly as read. `backdrop` is a string containing JSON, so keep its inner quotes escaped.

   ```
   blocks update --id TARGET --json {"styling":{"fontFamily":"system-serif","textColor":"#22223B #F2E9E4","backgroundColor":"#FFFDF7 #1A1A1F","separatorStyle":"washi(wave, #CAF0F8)"}}
   ```

   If the source has a `themeId` other than `default`, apply it first with `--theme-id`, then these values. Do not put a reference such as `@1.block.styling` inside the JSON; it is rejected.
5. Apply the block pattern with one `blocks update --json [...]` array, matching blocks by role. Map heading ranks in order: the target's top rank takes the source's top rank, even if one uses `h2` and the other `h3`.
6. Read the target again and compare it with both documents: the target's words, the source's look.

For a new, empty document in the same style: `blocks get SOURCE --depth 0; documents create --title "Name" --styling @1.block.styling`. This copies the page style only, so blocks added afterwards still need the pattern from step 2.

Do not copy a cover image unless asked; it usually belongs to the original document's content.
