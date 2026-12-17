# Changelog

All notable changes to the Orchestra Sites Claude plugin are documented here.
This project adheres to [Semantic Versioning](https://semver.org/).

## [0.1.1]

### Fixed
- The connector now has a plain URL, so you can connect it from Claude on the web
  and in the desktop app. Those apps showed the old environment-variable expression
  as the address, so setup couldn't be finished.

### Removed
- The `ORCHESTRA_MCP_URL` override and `.env.example`. To test against a dev
  server, add it as a separate connector (see the README).

## [0.1.0]

### Added
- Initial release: the `orchestra-sites` plugin bundling three skills and the
  Orchestra Sites MCP connector.
- **Skills**
  - `orchestra-brand` — fetch and answer questions about a brand's identity
    (colors, typography, logos, voice, press kit, team), with a full output
    field reference.
  - `on-brand-design` — proactively apply a brand as a design system to any
    visual artifact (charts, slides, mockups, websites, app UIs), with a
    token → CSS/Tailwind/Chart.js/Recharts/matplotlib cookbook; composes with
    other MCP connectors (data from there, design system from here).
  - `press-kit-pr` — press releases, boilerplate, coverage summaries, team
    bios, and journalist asset replies from the brand's press kit.
- **MCP connector** (`.mcp.json`) — OAuth endpoint by default
  (`/api/mcp`), env-overridable via `ORCHESTRA_MCP_URL`; a no-sign-in public
  endpoint (`/api/public/mcp`) serves published brands.
