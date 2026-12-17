# orchestra-sites-skills

Claude skills (and an MCP connector) for [Orchestra Sites](https://www.orchestra-site.com) —
hosted brand books and press kits.

This repo is a **Claude Code plugin marketplace**. The `orchestra-sites` plugin
bundles:

- **Skills** — domain knowledge for working with brand data (under `skills/`).
- **MCP connector** — the `orchestra-sites` MCP server (`.mcp.json`) that
  fetches brand data, so one install wires up both the know-how and the data
  access.

## Skills

| Skill | What it does |
| --- | --- |
| `orchestra-brand` | Fetch and answer questions about a brand's identity — colors, typography, logos, voice guidelines, press kit, and team. |
| `on-brand-design` | Apply a brand as a design system to anything visual: charts, slides, infographics, mockups, landing pages, websites, and app UIs — proactively, with the brand's exact colors and fonts. |
| `press-kit-pr` | Press & PR workflows: press releases, boilerplate, coverage summaries, team bios, and journalist asset replies. |

The skills compose with your other connectors: pull data from any MCP and
render it in your brand's design system.

## Install (Claude Code)

```
/plugin marketplace add orchestra-code/orchestra-sites-skills
/plugin install orchestra-sites@orchestra-sites-skills
```

This installs the skills and the `orchestra-sites` MCP connector.

### Authentication

The MCP connector talks to `https://app.orchestra-site.com/api/mcp` and
authenticates with **OAuth** — when you add it, your assistant opens a browser
to sign in with your Orchestra Sites account (one time). No API key to find or
paste.

Once connected:

- **Published brands** resolve for anyone by `domain` (e.g. `acme.com` or
  `brand-book.acme.com`) or slug — the same content as their public
  microsites.
- **Your own brands** — including unpublished drafts — via `list_my_brands` →
  `brandId`. All data is **read-only**.

### No Orchestra account? Use the public endpoint

Journalists, partners, and agencies can use
`https://app.orchestra-site.com/api/public/mcp` as a custom connector with
**no sign-in** — it serves published brands only.

## Use with Claude.ai / ChatGPT / other assistants

Add `https://app.orchestra-site.com/api/mcp` (or the public endpoint above) as
a custom MCP connector in your assistant's settings and complete the sign-in
(OAuth) prompt if using the authenticated endpoint. Then load / reference the
skills in this repo.

## MCP prompts (start here)

Prompts are the easiest entry point — pick one from your assistant's prompt
menu:

- `brand_overview` — summarize a brand's identity (palette, type, voice)
- `apply_brand_to_design` — build something on-brand (chart, slide, page, UI)
- `write_on_brand` — draft copy that follows the brand's voice do/don'ts
- `press_briefing` — boilerplate + coverage summary + bios + asset links
- `download_brand_assets` — organized download links incl. the design-system zip
- `audit_my_brand` — completeness check on one of your own brands (signed in)

## MCP tools

**Brand sections** (pass `domain`, `slug`, or — signed in — `brandId`):
`get_brand_overview`, `get_brand_colors`, `get_brand_typography`,
`get_brand_logos`, `get_brand_voice`, `get_press_kit`, `get_team`,
`get_media_assets`, `get_design_system`.

**Account:** `list_my_brands` (OAuth endpoint only).

Everything is read-only — nothing creates, edits, or publishes brand data.

## The design-system export

`get_design_system` returns a zip download URL and the brand's W3C DTCG design
tokens inline. The zip (`README.md`, `brand-guide.md`,
`tokens/design-tokens.json`, `css/brand.css`, `logos/`, `fonts/`) drops
straight into **Claude Design**'s design-system setup, and the tokens file
imports into **Figma** via any DTCG tokens plugin (e.g. Tokens Studio).

## Local development & testing

Test the plugin without publishing it. The connector URL in `.mcp.json` has to stay
a plain `https://` address: Claude on the web and the desktop app don't expand
environment variables there. To test against a dev server, add it as its own connector.

```bash
# Optional: add a dev MCP endpoint (kept out of the repo). For OAuth flows use a
# publicly reachable HTTPS URL (e.g. an ngrok tunnel); plain local works too:
claude mcp add --transport http orchestra-sites-dev http://localhost:3000/api/mcp

# Fastest loop — load the plugin from this directory (no install/marketplace).
# Edit files, then run /reload-plugins inside Claude Code to pick up changes.
claude --plugin-dir .

# Inside Claude Code:
#   /mcp                          → connect (completes the OAuth sign-in once); when using
#                                   orchestra-sites-dev, disable the plugin's own connector here
#   /orchestra-sites:orchestra-brand
```

To exercise the full marketplace + install flow against a local checkout:

```bash
# Inside Claude Code (absolute path works):
/plugin marketplace add /absolute/path/to/orchestra-sites-skills
/plugin install orchestra-sites@orchestra-sites-skills
```

Never commit a real dev URL.

## Releasing

```bash
claude plugin validate .
```

Bump `version` in `.claude-plugin/plugin.json` (semver) and record changes in
`CHANGELOG.md` for every release.
