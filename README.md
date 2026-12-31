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

## Requirement: connect Craft's MCP server

The skill contains instructions only. It works through Craft's MCP server (called a connector in some apps), which you connect and authorize yourself. Follow [Craft's setup guides](https://support.craft.do/en/integrate/mcp/setup-guides).

The server URL is `https://mcp.craft.do/my/mcp`. From a terminal:

Claude Code:

```bash
claude mcp add --transport http craft https://mcp.craft.do/my/mcp
```

Codex:

```bash
codex mcp add craft --url https://mcp.craft.do/my/mcp
```

## Install

While this repository is private, the GitHub-based steps work only for accounts that have access to it.

### Claude Code

Run this inside a session (Claude Code 2.1.337 or later):

```text
/plugin install hunterguinn/craft-notes-skill
```

Or clone the repository and load it for one session:

```bash
git clone https://github.com/hunterguinn/craft-notes-skill.git
```

```bash
claude --plugin-dir ./craft-notes-skill
```

### Claude apps

1. Download this repository as a zip (**Code > Download ZIP** on GitHub).
2. Open [your plugins](https://claude.ai/customize/plugins/yours) and select **Add > Upload plugin**.
3. Choose the zip.

### Codex

Copy the skill folder into `~/.agents/skills/`:

```bash
git clone https://github.com/hunterguinn/craft-notes-skill.git
```

```bash
mkdir -p ~/.agents/skills && cp -R craft-notes-skill/skills/craft-notes ~/.agents/skills/
```

Mention `$craft-notes` in a prompt to use it explicitly.

### Other tools

The [skills CLI](https://github.com/vercel-labs/skills) installs to many tools that support Agent Skills:

```bash
npx skills add hunterguinn/craft-notes-skill
```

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
