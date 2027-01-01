---
name: craft-notes
description: Create, edit, format and style documents in the Craft notes app (craft.do) through Craft's MCP server or connector. Use whenever the user mentions Craft, a Craft doc, page, card, daily note or docs.craft.do link, or asks to highlight, color, restyle, reformat, tidy up or reword anything stored in Craft, make one Craft doc look like another, or edit a Craft table, even for a small edit. Covers text styles, highlights, Focus and Block decorations, colors, fonts, alignment, cards, separators, tables, backdrops, covers and themes. Not for Minecraft, craft projects or Craft CMS.
---

# Craft notes

Craft stores a document as a tree of blocks. Each block has its text (`markdown`) plus separate properties such as `textStyle`, `color` and `font`. Most formatting failures come from sending ordinary Markdown and assuming the rest follows. Use Craft's own tags and properties, then read back what was saved.

Commands below go in the `command` input of the `craft_read` and `craft_write` tools from Craft's MCP server (called a connector in some apps). The tool names may carry a prefix, such as `mcp__Craft__craft_write`. These are not terminal commands, so do not run them in a shell. If the tools are missing, say that Craft's MCP server needs to be connected; do not hand over Markdown as if it had been applied.

## Workflow

1. **Find the target.** `search "Title" --limit 5` gives a `documentId`. For a Craft link, use `documents resolve-link <url>`; the ID inside the URL is not the block ID. If several documents match, ask which one.
2. **Read before editing.** `blocks get <id> --format json` shows IDs, properties and inline tags. Long pages return 50 direct children at a time; continue with `--cursor`.
3. **Change only what was asked.** Update individual blocks. Do not rewrite a page to change a sentence, and do not add emoji, headings or restyling nobody requested.
4. **Verify.** Read the changed blocks again and compare them with the request. "Updated block" is not proof: unknown `styling` keys are accepted and silently ignored.
5. **Report** what changed, include the document link the tool returned, and name anything that could not be applied.

If the user's wording is ambiguous between two controls (for example "make it yellow": highlight, text color or Block background), infer from nearby formatting in the document; ask only if that does not settle it.

## Bigger jobs

Read the matching file before starting:

- **Clean up a messy document, or make one match another:** [references/tidy-and-match.md](references/tidy-and-match.md). Show the plan and get a yes before changing anything.
- **Edit or format a table:** [references/tables.md](references/tables.md).

## Rewording without losing formatting

A `--markdown` update rebuilds the block's text. With plain replacement text:

| Lost | Kept |
|---|---|
| Title, Subtitle, Heading, Strong and Caption (become Body) | Alignment, font, block color |
| Bold, italic, links, highlights | List style, indentation, decorations |

So pick one of these:

- **Small wording change:** replace only the words, which leaves the other markup in place. The match is literal and changes the first occurrence.
  ```
  blocks get ID --depth 0; blocks update --id @1.block.id --markdown @1.block.markdown.replace("old words","new words")
  ```
- **Full rewrite:** pass the text style explicitly and retype the inline markup that should survive.
  ```
  blocks update --id ID --json {"markdown":"New wording with **bold** kept","textStyle":"h3"}
  ```

`- [ ]` in replacement text reopens a completed task. A standalone list marker resets indentation to 0, so pass `indentationLevel` for nested items.

## Format panel (text and blocks)

Use the names the user sees in the app and translate them:

| In Craft | JSON property | Markdown form |
|---|---|---|
| Title | `"textStyle":"h1"` | `# text` |
| Subtitle | `"textStyle":"h2"` | `## text` |
| Heading | `"textStyle":"h3"` | `### text` |
| Strong | `"textStyle":"h4"` | `#### text` |
| Body | `"textStyle":"body"` | plain text |
| Caption | `"textStyle":"caption"` | `<caption>text</caption>` |
| Page | `"type":"page","textStyle":"page"` | |
| Card | `"type":"page","textStyle":"card"` | |
| Bold, italic | | `**text**`, `*text*` |
| Strikethrough, inline code | | `~~text~~`, `` `text` `` |
| Checkbox | `"listStyle":"task"` | `- [ ]`, `- [x]` |
| Toggle | `"listStyle":"toggle"` | `+ text` |
| Bullet, numbered | `"listStyle":"bullet"` / `"numbered"` | `- text`, `1. text` |
| Indent, outdent | `"indentationLevel":0` to `5` | |
| Align | `"textAlignment":"left"`, `"center"`, `"right"`, `"justify"` | |
| Focus (side bar) | `"decorations":["quote"]` | `> text` |
| Block (filled box) | `"decorations":["callout"]` | `<callout>text</callout>` |
| Focus and Block | `"decorations":["quote","callout"]` | |
| Block font | `"font":"system"`, `"serif"`, `"mono"`, `"rounded"` | |

"Strong" is a block style, not bold text. The document title is the page's own title, so do not repeat it as a Title block.

**Clearing:** `"listStyle":"none"`, `"decorations":[]`, `"textAlignment":"left"`, `"font":"system"`, `"textStyle":"body"`.

**Toggles:** the contents are the following sibling blocks with a higher `indentationLevel`, not children of the toggle.

**Multi-block boxes:** give every block in the box the same decoration and color so they join visually.

## Highlights

A highlight colors the background behind part of a line:

```
<highlight color="yellow">these words</highlight>
```

- Named colors: `yellow`, `green`, `mint`, `cyan`, `blue`, `purple`, `pink`, `red`, `gray`.
- Gradients: `gradient-blue`, `gradient-purple`, `gradient-red`, `gradient-yellow`, `gradient-brown`. These color the letters, not the background.
- There is no `orange`; an unknown name fails the whole command. Use a custom color: `<highlight color="#FFB74D" colorDark="#7A4A00">text</highlight>`.
- Bold inside a highlight works: `<highlight color="pink">**text**</highlight>`. Do not nest highlights; put separate ones side by side.
- **Punctuation after the closing tag:** `</highlight>;` and `</highlight>)` are rejected with "Unexpected HTML token". Put the character inside the highlight instead: `<highlight color="yellow">March 3;</highlight> then` or `<highlight color="yellow">(March 3)</highlight>`. A comma, period, colon, `!` or `?` after the tag is fine.
- Use the tag, not the `==text==` shortcut. The shortcut can be saved as literal equals signs without any error.

To highlight words in an existing block without touching the rest:

```
blocks get ID --depth 0; blocks update --id @1.block.id --markdown @1.block.markdown.replace("key phrase","<highlight color=\"yellow\">key phrase</highlight>")
```

If the phrase appears more than once, include enough surrounding text to match the right one.

## Block color

`"color":"#RRGGBB"` applies to the whole block: it colors the text, or the box when the block has the Block decoration. Names are not accepted. Craft creates a dark-mode version unless `colorDark` is supplied.

Approximate values of the app's preset swatches, sampled from a dark-mode screenshot:

| Swatch | Hex | Swatch | Hex |
|---|---|---|---|
| Light gray | `#9F9FA8` | Mint | `#7BE9D5` |
| Dark gray | `#52525B` | Green | `#86E6B8` |
| Purple | `#DD72F8` | Light yellow | `#FCF193` |
| Blue | `#66A0F8` | Yellow | `#F8D455` |
| Cyan | `#60D0EF` | Red | `#ED6E6C` |

To match a color already in the document, copy both `color` and `colorDark` from that block.

**Limits:**
- Individual words cannot have a plain text color. Offer a highlight, a gradient highlight, or color on the whole block.
- A block color can be changed but not reset to default (`null`, `""` and `"none"` are rejected). To remove it, add an identical block without `color` beside it, verify that, then delete the original. This changes the block's ID and would break links to it or lose its comments and nested content, so tell the user first if it has any.

## Cards, pages and separators

```
blocks add --id PAGE --json [{"type":"page","textStyle":"card","cardLayout":"regular","markdown":"Card title","content":[{"type":"text","markdown":"Inside the card"}]}]
```

`cardLayout`: `small` and `square` sit in columns; `regular` and `large` are full width. A page can be turned into a card, or back, by updating `textStyle`.

Separator block: `{"type":"line","lineStyle":"regular"}`. Weights are `strong`, `regular`, `light`, `extraLight` and `pageBreak`.

Other blocks: `{"type":"code","rawCode":"...","language":"python"}`, `$formula$`, `[text](block://BLOCK_ID)`, `[text](date://YYYY-MM-DD)`. For tables, read [references/tables.md](references/tables.md) first.

## Style panel (whole page)

Apply these to the document's root block, or to a nested page or card: `blocks update --id PAGE <flags>`.

| In Craft | Flags |
|---|---|
| All Styles | `--theme-id <id>`; list with `blocks explore-themes --type page` |
| Backdrop | `--backdrop-type solid --backdrop-color #HEX`; `gradient --backdrop-colors "#A,#B"`; `image --backdrop-url URL`; `none` |
| Document Color | `--bg-color "#LIGHT #DARK"` |
| Text Color | `--text-color "#LIGHT #DARK"` |
| Cover Image | `--cover-url URL`, `none` to remove; find photos with `blocks search-unsplash <query>` |
| Separator Style | `--separator line`, `doodle`, or `washi --washi-pattern wave --washi-color #HEX` |
| Font | `--font system`, `system-serif`, `system-mono`, `system-rounded` |
| Wide Page | `--json {"styling":{"pageWidth":"wide"}}`, or `"default"` to turn off |

- Give page colors as a light and dark pair. A single value applies to both modes and can make text unreadable in one of them.
- Apply a theme first and individual changes after it, because a theme can replace the backdrop and card styling.
- To copy one document's look to another, pass the source's styling: `blocks get SOURCE --depth 0; documents create --title "Name" --styling @1.block.styling`.
- Tailored Style and the user's own saved styles cannot be applied by name. Set the individual properties, or copy from a document that already uses the style.

## Writing commands that parse

- Prefer `--json` for new content. An array adds many blocks at once and avoids Markdown guesswork.
- For text with an apostrophe, either leave the JSON unquoted or wrap it in single quotes and write the apostrophe as `\u0027`.
- Separate independent commands with `;`. When a command uses a result such as `@1`, the call can hold at most three commands.
- A batch stops at the first failure, but earlier commands have already been applied. Read the page before retrying so nothing is added twice.
- Separate paragraphs with a blank line in Markdown.

## When something is not covered here

Craft's connector changes, and its built-in help is current. Check `blocks add --help`, `blocks update --help` or `blocks learn text page line markdown table` before concluding that something is impossible. If the help disagrees with this skill, follow the help.
