<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="craft-notes: let AI edit your Craft docs without losing the formatting. Unofficial Agent Skill for the Craft app.">
</p>

**craft-notes** teaches your AI assistant how [Craft](https://www.craft.do) stores formatting. It can then reword, highlight and restyle your documents without flattening them into plain text.

Rewriting a line in Craft with ordinary Markdown can strip its heading style, bold, links and highlights:

<p align="center">
  <img src="./assets/readme/before-after.svg" width="100%" alt="Illustration of one edit, moving a launch date. An ordinary Markdown edit turns the heading into body text and loses the bold and the highlight. With craft-notes, the heading, bold and highlight all stay.">
</p>

[Install it](#install) · [Try a prompt](#try-it) · [Known limits](#known-limits)

## Clean up a messy doc

Even out the headings, fonts and colors without changing a word. The assistant shows you its plan and waits for your OK.

<p align="center">
  <img src="./assets/readme/tidy.svg" width="100%" alt="Illustration of a launch plan before and after a tidy. Before, it mixes fonts, heading styles, text colors and box colors. After, they all match, and the words, bold and highlight are unchanged.">
</p>

## Match another doc

Pick a document you like and give its look to another one: page colors, fonts, headings and boxes.

<p align="center">
  <img src="./assets/readme/match.svg" width="100%" alt="Illustration of three pages. Q1 plan has a cream page, blue serif heading and pale blue box. Q2 plan starts plain. Afterwards Q2 plan keeps its own words but has the look of Q1 plan.">
</p>

## Edit one part of a table

Change a cell, color, column width or formula and leave the rest alone.

<p align="center">
  <img src="./assets/readme/table.svg" width="100%" alt="Illustration of a budget table after one request. The first column is wider and the Total cell is green. The bold text, the highlight and every other cell are unchanged.">
</p>

<p align="center"><sub>These pictures are illustrations of the results, not screenshots of Craft.</sub></p>

## Also included

| Ask for | What you get |
| --- | --- |
| **Safer rewording** | New wording with the same heading, bold, links and highlights |
| **Craft's own names** | Title, Subtitle, Caption, Focus and Block, as you see them in the app |
| **Small details** | Highlights, block colors, fonts, alignment, cards and separators |
| **Whole-page style** | Backdrops, page colors, covers and themes |
| **A final check** | The assistant reads the document back to confirm what was saved |

## Try it

Swap in the name of one of your own documents:

```text
Clean up the formatting in my Launch plan in Craft, but don't change any words.
```

```text
Make my Craft doc Q2 plan look like Q1 plan.
```

```text
In my Craft budget table, color the Total cell green and make the first column wider.
```

```text
Reword the second paragraph of my Project brief in Craft, but keep the bold and the links.
```

```text
Put the three key takeaways in my Craft meeting notes in a green Block.
```

## Install

**You need:** a Craft account.

The skill works through Craft's own MCP server (called a connector in some apps). In Claude, the plugin already includes that connection, so you only sign in. For other tools, and if you get stuck, see [Craft's setup guides](https://support.craft.do/en/integrate/mcp/setup-guides).

### Claude Code

1. In a Claude Code session (version 2.1.337 or later), install the plugin:

   ```text
   /plugin install hunterguinn/craft-notes
   ```

2. Start a new session, run `/mcp`, select the **craft** server and sign in to Craft.

### Claude apps

1. On this repository's GitHub page, select **Code > Download ZIP**.
2. Open [your plugins](https://claude.ai/customize/plugins/yours), select **Add > Upload plugin** and choose the zip.
3. On the plugin's page, find Craft under **Connectors**, connect it and sign in. On Team and Enterprise plans, an owner may need to add it first.

### Codex

1. Download the skill:

   ```bash
   git clone https://github.com/hunterguinn/craft-notes.git
   ```

2. Copy it into your skills folder:

   ```bash
   mkdir -p ~/.agents/skills && cp -R craft-notes/skills/craft-notes ~/.agents/skills/
   ```

3. Connect Craft by following the Codex steps in [Craft's setup guides](https://support.craft.do/en/integrate/mcp/setup-guides).

### Other tools

1. Follow the [skills CLI's own instructions](https://github.com/vercel-labs/skills#readme) to add a skill from GitHub. For the source repository, use:

   ```text
   hunterguinn/craft-notes
   ```

2. Connect Craft by following the steps for your tool in [Craft's setup guides](https://support.craft.do/en/integrate/mcp/setup-guides).

### Check that it works

Ask: "Use the craft-notes skill to list the headings in my Craft doc *[title]*." You should get the headings back. If the assistant says Craft isn't connected, check that you're signed in to Craft.

## Known limits

- **Text color:** single words can't have their own text color. Use a highlight, or color the whole block.
- **Highlights:** there is no named orange, but a custom hex color works. Highlights can't be nested, and a `;` or `)` right after one has to go inside it.
- **Removing a block color:** you can change a color but not reset it. Removing it means replacing the block, which can break links to it or lose its comments and nested content. A tidy sets stray text to the default-looking color instead.
- **Tables:** if a cell holds its own page, the table's colors, widths and rows can't be changed. Single cells still can.
- **Saved styles:** Tailored Style and your own saved styles can't be applied by name.
- **Preset colors:** the swatch hex values are approximate, sampled from a dark-mode screenshot.
- **Batches:** if one command in a batch fails, the earlier ones have already been applied.
- **Changes in Craft:** if Craft's built-in help disagrees with the skill, the assistant is told to follow the help.

### Not tested yet

The skill has been tested only with Claude. Codex and every other tool are untested, and so are cover images and image backdrops.

## Privacy

This repository contains instructions and the address of Craft's own MCP server. It has no scripts or hooks, and it collects nothing. The server is run by Craft, not by this project. Its tools let your assistant read, create, edit and delete content in your Craft space. When you use the skill, your assistant sends commands, including document text, to that server. Craft's and your assistant's own privacy terms apply.

## License

[MIT](LICENSE). This is an independent, unofficial project. It is not made, sponsored or endorsed by Craft, Anthropic or OpenAI. Product names belong to their owners.
