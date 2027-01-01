<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="craft-notes: let AI edit your Craft docs without losing the formatting. Unofficial Agent Skill for the Craft app.">
</p>

**craft-notes** teaches your AI assistant how [Craft](https://www.craft.do) stores formatting. It can then reword, highlight and restyle your documents without flattening them into plain text.

Rewriting a line in Craft with ordinary Markdown can strip its heading style, bold, links and highlights:

<p align="center">
  <img src="./assets/readme/before-after.svg" width="100%" alt="Illustration of one edit, moving a launch date. An ordinary Markdown edit turns the heading into body text and loses the bold and the highlight. With craft-notes, the heading, bold and highlight all stay.">
</p>

[Install it](#install) · [Try a prompt](#try-it) · [Known limits](#known-limits)

## What it can do

- **Reword safely.** Change a sentence and keep its heading, bold, links and highlights.
- **Speak Craft.** Ask for a Title, Subtitle, Caption, Focus or Block by the name you see in the app.
- **Tidy a messy doc.** Even out headings, fonts and colors without changing a word. You approve the plan first.
- **Match another doc.** Give one document the look of another.
- **Edit tables carefully.** Change a cell, color or column width and leave the rest alone.
- **Style the details.** Add highlights, block colors, fonts, alignment, cards and separators.
- **Style whole pages.** Set backdrops, page colors, covers and themes.
- **Check its work.** The assistant reads the document back to confirm what was saved.

## Try it

- "In my Craft doc *Trip plan*, highlight the booking deadline in yellow."
- "Reword the second paragraph of my *Project brief* in Craft, but keep the bold and the links."
- "Put the three key takeaways in my Craft meeting notes in a green Block."
- "Clean up the formatting in my *Launch plan* in Craft, but don't change any words."
- "Make my Craft doc *Q2 plan* look like *Q1 plan*."
- "In my Craft budget table, color the Total cell green and make the first column wider."
- "Turn the *Resources* page in Craft into a card and add a light separator above it."

## Install

**You need:** a Craft account.

Pick your tool and follow its steps. Each one installs the skill, then connects Craft's MCP server (called a connector in some apps), which the skill needs in order to work. If you get stuck connecting Craft, see [Craft's setup guides](https://support.craft.do/en/integrate/mcp/setup-guides).

### Claude Code

1. In a Claude Code session (version 2.1.337 or later), install the plugin:

   ```text
   /plugin install hunterguinn/craft-notes-skill
   ```

2. In a terminal, connect Craft:

   ```bash
   claude mcp add --transport http craft https://mcp.craft.do/my/mcp
   ```

3. Start a new session, run `/mcp`, select **craft** and sign in.

### Claude apps

1. On this repository's GitHub page, select **Code > Download ZIP**.
2. Open [your plugins](https://claude.ai/customize/plugins/yours), select **Add > Upload plugin** and choose the zip.
3. In Claude's connector settings, add a custom connector with the URL `https://mcp.craft.do/my/mcp` and sign in.

### Codex

1. Download the skill:

   ```bash
   git clone https://github.com/hunterguinn/craft-notes-skill.git
   ```

2. Copy it into your skills folder:

   ```bash
   mkdir -p ~/.agents/skills && cp -R craft-notes-skill/skills/craft-notes ~/.agents/skills/
   ```

3. Connect Craft, and sign in when asked:

   ```bash
   codex mcp add craft --url https://mcp.craft.do/my/mcp
   ```

### Other tools

1. Install with the [skills CLI](https://github.com/vercel-labs/skills), which needs Node.js 22.20 or later:

   ```bash
   npx skills add hunterguinn/craft-notes-skill
   ```

2. Add `https://mcp.craft.do/my/mcp` as an MCP server in your tool's settings and sign in.

### Check that it works

Ask: "Use the craft-notes skill to list the headings in my Craft doc *[title]*." You should get the headings back. If the assistant says Craft's MCP server needs to be connected, repeat the connection step.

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

This repository contains instructions only: no scripts, hooks or servers, and it collects nothing. When you use the skill, your assistant sends commands, including document text, to the Craft MCP server you connected. Craft's and your assistant's own privacy terms apply.

## License

[MIT](LICENSE). This is an independent, unofficial project. It is not made, sponsored or endorsed by Craft, Anthropic or OpenAI. Product names belong to their owners.
