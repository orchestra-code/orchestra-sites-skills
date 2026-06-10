---
name: press-kit-pr
description: Press and PR workflows powered by a brand's Orchestra Sites press kit — write press releases and boilerplate "about" copy, summarize press coverage, produce team bios and headshots, build media pages, and hand journalists logo and media downloads. Use when the user is doing PR, media outreach, announcements, award or speaker submissions, or responding to journalist requests for a brand.
---

# Press kit & PR workflows

Every Orchestra Sites brand can publish a **press kit** at
`press-kit.<domain>`: boilerplate, press coverage, team bios with headshots,
logos, and media imagery. This skill turns that data into PR deliverables via
the `orchestra-sites` MCP server. Everything is read-only — you produce the
copy and asset packages; the user publishes them.

## Tools

- `get_press_kit` — boilerplate ("about" copy), tagline, founding year, press
  contact, press items (articles / videos / press releases), logo summary.
- `get_team` — names, titles, pronouns, bios, socials, headshot URLs.
- `get_brand_logos` / `get_media_assets` — downloadable asset URLs.
- `get_brand_voice` — tone rules; **run all PR copy through the do/don't
  lists**.
- `get_brand_overview` — orientation + the live press-kit URL.

Identify the brand by `domain` (preferred) or `slug`; signed-in users can use
a `brandId` from `list_my_brands` for unpublished press kits.

## Recipes

**Boilerplate paragraph.** `get_press_kit` → use `boilerplate` as the
canonical base; if empty, compose one from `summary`, `tagline`, and
`foundingYear`. Offer short (~50 words) and standard (~100 words) versions.
Never contradict the stored boilerplate.

**Press release.** `get_press_kit` + `get_brand_voice`. Skeleton: headline →
dateline → lede (what/why now) → two quote slots (pull names/titles from
`get_team`) → body → boilerplate verbatim as the final "About" section →
press contact. Check every sentence against the voice don'ts.

**Coverage summary.** Group `pressItems` by `kind` (articles, videos, press
releases), order by `publishedAt` descending, cite publisher and date, and
link each item. Useful for "what's our recent coverage?" and for press-page
copy.

**Bios.** From `get_team`: one-liner (name — title), short bio (~50 words),
and full bio (the stored `bio`). Include pronouns when present and the
primary headshot URL alongside each bio.

**Journalist asset reply.** When someone needs assets: `get_brand_logos`
(list by kind/variant with formats and URLs), headshots from `get_team`,
imagery from `get_media_assets`, plus the design-system zip from
`get_design_system` as the "everything" link. Format as a short, paste-able
reply.

**Award / speaker submissions.** Boilerplate + relevant team bio + coverage
highlights as proof points, trimmed to the submission's word limits, voice-
checked.

## Always

- End deliverables that journalists will see with the live press-kit URL
  (from `get_brand_overview` / `get_press_kit`) so recipients can self-serve.
- Use stored facts only — founding year, titles, quotes attribution. If a
  fact is missing (no contact, no boilerplate), say so and suggest the user
  add it in Orchestra Sites rather than inventing it.
- Match the brand voice in every artifact; when no voice is defined, default
  to clear, neutral newsroom style.
