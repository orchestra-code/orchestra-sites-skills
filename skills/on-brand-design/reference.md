# Applying Orchestra Sites brand tokens — cookbook

Concrete mappings from `orchestra-sites` MCP output to common targets. The
authoritative values come from `get_brand_colors`, `get_brand_typography`,
and `get_design_system` (`designTokens`, W3C DTCG format).

## CSS custom properties

From `get_brand_colors` (or the zip's `css/brand.css`, which is pre-built):

```css
:root {
  --color-ocean-blue: #0F62FE;        /* colors[].hex, name → slug */
  --color-ocean-blue-10: #E8F1FF;     /* colors[].shades["10"] (lighter) */
  --color-ocean-blue-90: #06234D;     /* colors[].shades["90"] (darker) */
  --gradient-sunrise: linear-gradient(45deg, #FF0080 0%, #FF8C00 100%);  /* gradients: use .css verbatim */
  --font-heading: 'Fraunces', sans-serif;   /* typography: usage HEADING */
  --font-body: 'Inter', sans-serif;         /* usage BODY (fallback: first font) */
}
```

Load fonts first: `<link rel="stylesheet" href="{googleFontsCssHref}">` for
Google families; inline the returned `fontFaceCss` for custom fonts.

## Tailwind (v4 inline theme)

```css
@theme {
  --color-brand: #0F62FE;
  --color-brand-10: #E8F1FF;
  --font-heading: "Fraunces", serif;
  --font-body: "Inter", sans-serif;
}
```

Then `bg-brand`, `text-brand-10`, `font-heading`, etc.

## Chart.js

```js
const palette = colors.filter(c => c.type === "solid");
const primary = palette.find(c => c.tags.includes("primary")) ?? palette[0];

new Chart(ctx, {
  data: { datasets: [{ backgroundColor: primary.hex, /* focal series */ }] },
  options: {
    // Categorical series: distinct palette colors in palette order.
    // Sequential scale: one color's shade ramp, light → dark.
    plugins: { legend: { labels: { font: { family: bodyFamily } } } },
    scales: { x: { ticks: { font: { family: bodyFamily } } },
              y: { ticks: { font: { family: bodyFamily } } } },
  },
});
```

## Recharts

```jsx
<Bar dataKey="value" fill={primary.hex} />
{/* sequential: shades ramp */}
{Object.values(primary.shades ?? {}).map((hex, i) => <Cell key={i} fill={hex} />)}
<XAxis tick={{ fontFamily: bodyFamily }} />
```

## matplotlib

```python
palette = [c["hex"] for c in colors if c["type"] == "solid"]
plt.rcParams["axes.prop_cycle"] = plt.cycler(color=palette)
plt.rcParams["font.family"] = body_family   # font must be available to the renderer
# Sequential colormap from one color's ramp:
cmap = matplotlib.colors.LinearSegmentedColormap.from_list("brand", list(shades.values()))
```

## DTCG tokens (`designTokens` / `tokens/design-tokens.json`)

```
color.<slug>                  → { $type: "color", $value: "#0F62FE" }            // no shades
color.<slug>.default + .<lvl> → group when the color has a shade ramp
gradient.<slug>               → { $type: "gradient", $value: [{ color, position 0–1 }] }
                                 ($extensions["com.orchestra.brand"].css = ready CSS)
typography.fontFamily.heading|body|display|mono → { $type: "fontFamily", $value: ["Inter", "sans-serif"] }
typography.fontWeight.<role>-<weight>           → { $type: "fontWeight", $value: 700 }
```

CMYK, Pantone, and tags ride under `$extensions["com.orchestra.brand"]`.
Import into Figma with any DTCG tokens plugin (Tokens Studio, Variables
Import, …) or feed to Style Dictionary v4+.

## Slide decks / documents

- Title slide: brand logo (SVG, correct variant for the background) + heading
  font; body slides: heading font for titles, body font for content.
- Backgrounds: `background`-tagged color, or white with primary used as the
  accent — not full-bleed primary on every slide.
- Charts inside decks follow the chart rules above.

## Logo placement

| Background | Variant to request |
| --- | --- |
| Light / white | `COLOR` (or `BLACK` / `MONO_LIGHT` for monochrome contexts) |
| Dark / photo | `WHITE` or `MONO_DARK` |

Kinds: `ISOTYPE` (mark only — avatars, favicons), `HORIZONTAL` (headers),
`VERTICAL` (square-ish spaces), `WORDMARK` (text-only contexts). Keep clear
space; never stretch, recolor, or add effects.
