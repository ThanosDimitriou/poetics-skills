# Poetics Skills

On-brand document, presentation, and social asset generation for the Poetics team — backed by a
single branding spec that updates everything downstream when it changes.

**New here? Start with [`INSTALL.md`](INSTALL.md)** — step-by-step setup for whichever tool you
actually use (no AI, ChatGPT/Gemini, Claude Code, or VS Code/Cursor/Windsurf/JetBrains/Claude
Desktop via MCP).

**Set up? Read [`HANDBOOK.md`](HANDBOOK.md)**: what to ask for, how to work with Claude on it, the
rules, and what to do when something looks off.

## Four ways to use this

### 1. Any AI tool, or by hand — `brand-kit/`

`brand-kit/` is the portable core: the brand spec, logo/font assets, and Python renderer scripts.
Nothing in it is Claude-specific. Point ChatGPT, Gemini, or any other tool at `brand-kit/brand.md`
as context, or skip AI entirely and run the scripts yourself. See
[`brand-kit/guides/using-outside-claude-code.md`](brand-kit/guides/using-outside-claude-code.md).

```
brand-kit/                (a link to plugins/brand/brand-kit, the real folder)
├── brand.md              ← company facts, logo rules, voice, social sizes
├── design-system.md      ← how decks, proposals and documents look (the website's system)
├── assets/                 logos, self-hosted fonts
├── photos/                 the photo library index (the photos stay on the owner's machine)
├── scripts/                build-deck.py, build-doc-pdf.py, build-doc.py, audit-deck.py, photo-library.py, build-social.py
├── templates/              deck starters (decks/), the social studio (social-carousel/, video-thumb/; source in _src/ + build-social-editors.py), social feed style examples (social-styles/)
├── schemas/                the document content schema
└── guides/                 voice, deck copy, anti-slop, proposal playbook, using it outside Claude Code
```

### 2. Claude Code — `plugins/brand`

A thin wrapper around the same `brand-kit/` files, packaged as a Claude Code plugin: skills
auto-trigger on natural requests ("make a Poetics deck," "write a branded doc," "is this
on-brand?") and take priority over Claude's generic `pptx`/`docx`/`pdf` skills.

**Zero-command install:** the marketplace registration and plugin install are committed in
`.claude/settings.json` — just `git clone` and open the repo in Claude Code, it's already active.
Confirm with `claude plugin list`.

### 3. Any MCP-compatible editor/CLI — `mcp-server/`

VS Code, Cursor, Windsurf, JetBrains, and Claude Desktop all support connecting to
[MCP](https://modelcontextprotocol.io) servers. `mcp-server/` wraps `brand-kit/` as MCP
resources/tools/prompts, so those tools get the same auto-triggering and tool-calling behavior as
the Claude Code plugin, without being locked to Claude Code.

**VS Code and Cursor:** zero-command — `.vscode/mcp.json` and `.cursor/mcp.json` are committed and
auto-discovered on opening the folder.
**Claude Desktop and Windsurf:** one command — `bash mcp-server/install.sh` (no project-folder
concept for those to auto-discover config from, so it safely merges the entry into their global
config for you).
See [`mcp-server/README.md`](mcp-server/README.md) for details and any other client.

Lighter-weight, config-only awareness (no tool-calling, just pointing the AI at `brand.md`) is
also wired up via `.cursorrules` and `.github/copilot-instructions.md` for editors that read
those files but don't yet support MCP.

### 4. claude.ai / Claude Desktop **chat** — `claude-skills/poetics-brand.zip`

This is different from #2: Claude Code plugin skills assume a local git clone; claude.ai/Claude
Desktop's separate **Skills** feature (Settings → Capabilities → Skills) runs in a hosted sandbox
with no access to your files, so it needs everything bundled inside the upload itself. Download
[`claude-skills/poetics-brand.zip`](claude-skills/poetics-brand.zip) and upload it there — see
[`claude-skills/README.md`](claude-skills/README.md).

**Not currently possible the same way:** ChatGPT and Gemini don't have an equivalent "upload a
private skill package" mechanism. Getting real tool-calling there would mean hosting the renderer
scripts as a public web API and building a Custom GPT Action / Gemini Extension against it — a
meaningfully different, bigger project than packaging a skill, and not something built here. The
`brand-kit/` path (#1) — pasting `brand.md` into those tools' custom instructions — is the
practical option for ChatGPT/Gemini today.

## Updating the brand

Edit [`brand-kit/brand.md`](brand-kit/brand.md) directly and save. There's no build step, no
sync process, and no approval workflow — every skill and script reads the file fresh each time it
runs. If you're not sure what's safe to change, the file's own "Open questions" section flags
anything still unresolved.

## Repo layout

```
brand-kit/            portable brand core (see above) — works with or without Claude
marketplace.json       Claude Code marketplace manifest
.claude-plugin/         mirror consumed by Claude Code
.claude/settings.json   commits the plugin as pre-installed for anyone who clones the repo
plugins/brand/           the thin Claude Code skill wrapper
mcp-server/              MCP server wrapper + install.sh for Claude Desktop/Windsurf
.mcp.json, .vscode/mcp.json, .cursor/mcp.json   committed MCP config, auto-discovered on open
.cursorrules             lightweight brand pointer for Cursor
.github/copilot-instructions.md   lightweight brand pointer for GitHub Copilot
claude-skills/           self-contained chat Skill bundle for claude.ai / Claude Desktop
fabric-master/           Workable's reference marketplace (untouched, for inspiration only)
```

## Status

Decks, proposals, documents and social assets follow the Poetics Website's design system
(`brand-kit/design-system.md`, since November 2026): off-white paper and ink, light by default,
Instrument Serif and Inter Tight, aperture-shaped photographs, one voice
(`guides/writing-on-brand-copy.md`). Decks come in four variants (standard, curation,
co-branded, proposal); every proposal is a practical A4 quote sheet; documents are A4 reports and
one-pagers. `build-deck.py --check` renders every page and reports overflow and spacing problems.

The social studio (feed posts, carousels and stories in all three feed styles, by hand) and the video
thumbnail editor work offline in a browser. `scripts/build-social.py` renders the same styles from a
deck JSON, the format the studio saves. Not written yet: team bios.
