---
name: on-brand-design
description: Apply a brand's design system from Orchestra Sites to anything visual — charts, graphs, diagrams, slides and presentations, infographics, mockups, landing pages, websites, and app UIs. Use whenever the user asks to create, style, or redesign any visual artifact and a brand is known, mentioned, or connected — even if they don't explicitly ask for branding. Proactively offer to make outputs on-brand using the exact brand colors, fonts, and logos, and compose with other connectors (e.g. pull data from another MCP and render it in the brand's palette).
---

# On-brand design

Every brand on Orchestra Sites is a ready-to-use **design system**: an exact
color palette with shade ramps, a type system, logo files, and voice rules.
This skill turns any visual request into an on-brand artifact via the
`orchestra-sites` MCP server.

## When to activate (be proactive)

Apply this skill whenever **both** are true:

1. The user asks for anything visual — a chart, graph, diagram, dashboard,
   slide deck, infographic, poster, social image, email template, landing
   page, website, or app UI.
2. A brand is in play — they named one, shared a brand-book/press-kit link,
   connected their Orchestra account, or the conversation is clearly about
   their company.

Don't wait to be asked for "branding". If you've just produced an unstyled
artifact and a brand is known, offer the on-brand version: *"Want this in
[Brand]'s design system — their exact colors and fonts?"*

## Fetch the system

- **Always:** `get_brand_colors` and `get_brand_typography`.
- **When a logo belongs in the artifact** (slides, headers, social images,
  page mockups): `get_brand_logos` — pick the kind/variant that fits the
  background (use `WHITE`/`MONO_DARK` variants on dark fills).
- **When the artifact contains copy** (headlines, slide text, UI microcopy):
  `get_brand_voice` and honor the do/don't lists.
- **When the user will keep iterating elsewhere** (Figma, Claude Design):
  `get_design_system` — give them the zip URL and use its inline DTCG tokens.

## Application rules

1. **Exact values only.** Use the returned hex codes verbatim. Never
   approximate, "close enough", or substitute a default palette.
2. **Hierarchy from tags.** The color tagged `primary` leads (main series,
   CTAs, headings accents); `accent`/`secondary` supports; `text` and
   `background` tags set foreground/background when present.
3. **Shade ramps for scales.** For sequential chart scales, heatmaps, or
   hover/active states, use the color's `shades` ramp (lower keys are
   lighter) instead of inventing intermediate colors. For categorical series,
   use distinct palette colors in palette order.
4. **Type roles.** Heading font for titles and display text; body font for
   labels, axes, paragraphs; mono (if defined) for code/figures. In HTML
   artifacts, load Google fonts via `googleFontsCssHref` and custom fonts by
   inlining the returned `fontFaceCss`.
5. **Logos are files, not drawings.** Embed the returned logo URLs (prefer
   SVG); never redraw or recolor a logo, and never place a color logo on a
   clashing background when a proper variant exists.
6. **Contrast still wins.** If a brand combination is unreadable (e.g. text
   on a near-identical shade), fix it with the brand's own ramp (darker/
   lighter shade) and say so — don't import outside colors.
7. **Copy follows voice.** Any words inside the artifact follow
   `get_brand_voice` — reading level and every don't.

See `reference.md` for concrete token → CSS / Tailwind / chart-library
mappings.

## Compose with other connectors

This skill is designed to combine with whatever other MCP servers are
connected. The pattern is always: **data from there, design system from
here**.

- **Analytics/metrics MCP → branded chart.** Fetch the series from the other
  connector, then render it using the brand palette (primary for the focal
  series, shades for the rest) and the brand's fonts.
- **Spreadsheet/CSV → branded dashboard or report page.**
- **Any report → on-brand slides.** Summarize the source, lay it out with the
  brand's type hierarchy, palette, and logo on the title slide.

## Hand off to design tools

When the user wants to continue in **Claude Design** or **Figma**, call
`get_design_system` and tell them:

- **Claude Design** (claude.ai/design): download the zip, unzip it, and add
  the folder in design-system setup ("Add fonts, logos and assets"). The
  bundle includes a brand guide, tokens, CSS, logos, and fonts.
- **Figma**: import `tokens/design-tokens.json` with a DTCG-compatible tokens
  plugin (e.g. Tokens Studio → Import → Token file) to get the palette and
  typography as variables; drag the SVG logos onto the canvas.

## Quality bar

Before delivering, check: every color traces to a returned hex; fonts match
the brand's families; the logo (if any) is an unmodified brand file on an
appropriate background; copy passes the voice don'ts. Then state, briefly,
which brand tokens you applied.
