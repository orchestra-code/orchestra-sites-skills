# Orchestra Sites MCP — output field reference

Exact shapes returned by the `orchestra-sites` MCP tools. All tools return a
JSON object; fields are `null` when the brand hasn't filled them in.

## Identifiers (input)

Every brand tool accepts exactly one of:

| Field | Notes |
| --- | --- |
| `domain` | Apex (`acme.com`) or microsite host/URL (`brand-book.acme.com`, with or without scheme/path). `www.` and microsite prefixes are stripped server-side. |
| `slug` | Per-organization unique. Public lookups match the first *published* brand with that slug. |
| `brandId` | OAuth endpoint only. From `list_my_brands`. Bypasses the publish gate (drafts visible) but requires organization membership. |

## get_brand_overview

```
name, slug, domain, tagline, summary, about (markdown), foundingYear, contactAddress,
microsites: { brandBook: { published, url }, pressKit: { published, url } },
sections: { colors, fonts, logos, voiceCharacteristics, pressItems, teamMembers, mediaItems }  // counts
```

## get_brand_colors

```
paletteDescription,
colors: [{
  name, slug, tags: string[],          // tags like "primary", "accent", "text", "background"
  description,
  type: "solid" | "gradient" | "unknown",
  // solid:
  hex,                                  // exact value — never approximate
  shades: { "<level>": hex } | null,    // tint/shade ramp, keys like "10".."90" (lower = lighter)
  cmyk: { c, m, y, k } | null,
  pantone: string | null,
  // gradient:
  angleDegrees, stops: [{ position (0–100), hex }], css   // ready linear-gradient()
}]
```

## get_brand_typography

```
fonts: [{
  name,                                // display name (custom fonts: the family name to use)
  family,                              // CSS family name
  source: "GOOGLE" | "CUSTOM",
  usage: "HEADING" | "BODY" | "DISPLAY" | "MONO" | null,
  description,
  variants: [{ weight, italic }],      // Google fonts: selected variants
  googleFontsCssHref,                  // <link>/@import URL (Google fonts only)
  fontFaceCss,                         // ready @font-face block(s) with absolute URLs (custom only)
  files: [{ weight, style, format, url }]   // custom font binaries (woff/woff2/ttf/otf)
}]
```

## get_brand_logos

```
logos: [{
  name,
  kind: "ISOTYPE" | "HORIZONTAL" | "VERTICAL" | "WORDMARK",
  variant: "COLOR" | "BLACK" | "WHITE" | "MONO_DARK" | "MONO_LIGHT",
  description,                         // usage notes
  files: [{ format (svg/png/jpg/ai/pdf/eps), width, height, url }]
}]
```

`MONO_DARK` = monochrome for dark backgrounds; `MONO_LIGHT` = for light ones.

## get_brand_voice

```
overview,                              // prose voice description
targetGradeLevel,                      // target reading grade level (number)
readingEase,                           // Flesch-style reading ease target
examples,                              // markdown writing examples
characteristics: [{ label, description, do: string[], dont: string[] }]
```

Treat each `dont` entry as a hard constraint when writing copy.

## get_press_kit

```
name, tagline, summary,
boilerplate,                           // markdown "about" copy — the canonical company paragraph
foundingYear, contactAddress, pressKitUrl,
pressItems: [{ title, url, publisher, kind: "ARTICLE" | "VIDEO" | "PRESS_RELEASE", publishedAt, description }],
logoSummary: [{ kind, variant, formats: string[] }]
```

## get_team

```
teamMembers: [{
  name, title, pronouns, bio,
  socials: [{ ... }],                  // platform/url objects as entered
  headshots: [{ role: "PRIMARY" | "ALTERNATE", url }]
}]
```

## get_media_assets

```
mediaItems: [{
  name,
  kind: "PRODUCT" | "TEAM" | "BACKGROUND" | "OTHER",
  description,
  files: [{ format, width, height, url }]
}]
```

## get_design_system

```
downloadUrl,                           // the design-system zip
note,                                  // what's in the zip + whether the URL needs a signed-in session (drafts)
draftDownloadUrl?,                     // authed saas download when called with brandId on a published brand
designTokens                           // W3C DTCG tokens object, inline (color, gradient, typography groups)
```

The zip contains `README.md`, `brand-guide.md`, `tokens/design-tokens.json`
(W3C DTCG), `css/brand.css`, `logos/`, and `fonts/` — ready to drop into
Claude Design or import into Figma via a DTCG tokens plugin.

## list_my_brands (OAuth only)

```
organizations: [{
  name, slug, role,                    // the user's role in the org
  brands: [{ brandId, name, slug, domain,
             brandBook: { published, url }, pressKit: { published, url } }]
}]
```

## Asset URLs

All asset URLs (logos, fonts, headshots, media) are absolute, public, and
served through the brand's microsite image proxy — they can be downloaded,
hot-linked in HTML artifacts, or passed to other tools directly.
