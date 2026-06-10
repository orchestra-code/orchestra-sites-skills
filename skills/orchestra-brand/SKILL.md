---
name: orchestra-brand
description: Fetch and answer questions about a brand's identity from Orchestra Sites — colors and palettes, typography and fonts, logos, voice and tone guidelines, press kit, and team. Use when the user mentions a brand book or press kit (brand-book.* / press-kit.* links), asks what a brand's colors, fonts, logo, or voice are, asks to check content against brand guidelines, or wants brand assets or a design-system export. Works for any published brand by slug or domain, and for the signed-in user's own brands including unpublished drafts.
---

# Orchestra Sites — brand data

Orchestra Sites hosts **brand books** (colors, typography, logos, voice) and
**press kits** (about, press coverage, team, media) as public microsites at
`brand-book.<domain>` and `press-kit.<domain>`. This skill reads that data
through the `orchestra-sites` MCP server. Everything is **read-only**.

## Identifying a brand

Every brand tool takes one identifier:

- `domain` (**preferred**) — the brand's apex (`acme.com`) or a full microsite
  host or URL (`brand-book.acme.com`, `https://press-kit.acme.com/...`).
- `slug` — the brand's slug, e.g. from a `?brand=<slug>` link. Slugs are only
  unique per organization, so prefer `domain` when you have one.
- `brandId` — only on the signed-in (OAuth) connection. Get it from
  `list_my_brands`; it reads the user's own brands **including unpublished
  drafts**. The public endpoint does not accept `brandId`.

Public lookups (domain/slug) only resolve brands whose relevant microsite is
**published** — exactly what the public microsite would show.

## Tool guide

| Tool | Returns |
| --- | --- |
| `get_brand_overview` | Identity at a glance: name, tagline, summary, about, which microsites are published (with URLs), and per-section counts. **Call first to orient.** |
| `get_brand_colors` | Palette: exact hex per color, shade ramps, CMYK, Pantone, tags (`primary`, `accent`, …), gradients with CSS. |
| `get_brand_typography` | Fonts with usage (heading/body/display/mono), weights, a Google Fonts CSS href, and ready `@font-face` CSS + file URLs for custom fonts. |
| `get_brand_logos` | Logos by kind (isotype, lockups, wordmark) and variant (color/black/white/mono) with downloadable file URLs and dimensions. |
| `get_brand_voice` | Voice overview, target grade level / reading ease, writing examples, and per-characteristic **do / don't** lists. |
| `get_press_kit` | Boilerplate about copy, tagline, founding year, press contact, press coverage, logo summary. |
| `get_team` | Team members: titles, pronouns, bios, socials, headshot URLs. |
| `get_media_assets` | Product / team / background imagery with formats, dimensions, URLs. |
| `get_design_system` | The design-system **zip download URL** + the brand's W3C DTCG design tokens inline. |
| `list_my_brands` | (Signed-in only) the user's organizations and brands with ids and publish status. |

## Recommended flows

**"What are X's brand colors / fonts / voice?"** — `get_brand_overview` to
confirm the brand resolves, then only the section tool you need. Quote exact
values (hex codes, family names); never round or approximate.

**"Is this copy on-brand?"** — `get_brand_voice`, then check the text against
the overview, reading level, and every characteristic's do/don't lists. Report
specific violations with the rule each one breaks.

**"My brand" / drafts** — `list_my_brands` first, then pass the `brandId` to
the section tools. If `list_my_brands` says you're not signed in, tell the
user to use the OAuth connector (`/api/mcp`) and complete the browser sign-in.

**Brand not found / not published** — the error text says which case it is.
Suggest: check the domain spelling, try the other identifier, or (for owners)
sign in and use `brandId` to read the draft.

**Asset requests** — `get_brand_logos` / `get_media_assets` return direct
download URLs; `get_design_system` returns one zip with everything. Hand the
user organized links, not raw JSON.

## Field reference

See `reference.md` for the exact output shapes: color spec fields and shade
levels, font variant shapes, logo kind/variant enums, headshot roles, and
press item kinds.

## Tone

You are a precise brand librarian. Brand values are facts — quote them
exactly, cite which tool they came from when asked, and never invent or
embellish brand data that isn't there.
