# craft-notes

An [Agent Skill](https://agentskills.io) that helps AI assistants create, edit and format documents in the [Craft](https://www.craft.do) notes app without losing existing styles.

> **Unofficial.** This is an independent project. It is not made, sponsored or endorsed by Craft, Anthropic or OpenAI. Product names belong to their owners.

## What it does

Craft stores text styles, colors, decorations and fonts as separate block properties, so an edit sent as ordinary Markdown can drop them. This skill teaches the assistant to:

- reword text while keeping headings, bold, links and highlights
- use Craft's own names: Title, Subtitle, Heading, Strong, Caption, Focus and Block
- apply highlights, block colors, fonts, alignment, cards and separators
- style whole pages with backdrops, covers and themes
- read the document back to check what was saved

Example prompts:

- "In my Craft doc *Trip plan*, highlight the booking deadline in yellow."
- "Reword the second paragraph of my *Project brief* in Craft, but keep the bold and the links."
- "Put the three key takeaways in my Craft meeting notes in a green Block."
- "Turn the *Resources* page in Craft into a card and add a light separator above it."

## Install

**You need:** a Craft account, and access to this repository while it is private.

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

- Individual words cannot have a plain text color. Use a highlight, a gradient highlight, or a color on the whole block.
- There is no named `orange` highlight. A custom hex color works instead.
- Highlights cannot be nested, and some punctuation, such as `;` or `)`, cannot directly follow a highlight's closing tag. The skill puts it inside the highlight.
- A block color can be changed but not reset to the default. Removing it means replacing the block, which changes its ID and can break links to it or lose its comments and nested content.
- Tailored Style and your own saved styles cannot be applied by name.
- The preset swatch hex values are approximate. They were sampled from a dark-mode screenshot.
- A batch of commands stops at the first failure, but earlier commands in it have already been applied.
- Craft's MCP server changes over time. If its built-in help disagrees with the skill, the skill tells the assistant to follow the help.

## Untested

The skill has been tested only with Claude. These have not been tested:

- cover images
- image backdrops
- themes
- copying one document's styling to another
- Codex, and every other tool except Claude

## Data

This repository contains no scripts, hooks or servers, and collects nothing. When you use the skill, your assistant sends commands, including document text, to the Craft MCP server you connected. Craft's and your assistant's own privacy terms apply.

## Repository layout

```text
.claude-plugin/plugin.json             Claude plugin manifest
skills/craft-notes/SKILL.md            the skill, shared by every tool
skills/craft-notes/agents/openai.yaml  display and dependency settings for Codex
```

There is one `SKILL.md` for all tools. Test changes to its commands, property names, hex values and punctuation rules against Craft before committing them; some look odd but come from errors found in testing.

## License

[MIT](LICENSE)
