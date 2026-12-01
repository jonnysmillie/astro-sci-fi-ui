# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
when version tags are published.

## [Unreleased]

### Changed

- Replace the `/intel` YouTube feed. The EarthCam Times Square live recording (`rnXIjl_Rzy4`) is no longer playable. The panel now loops NASA Johnson’s public-domain “Earth from Space in 4K – Expedition 65 Edition”.
- Upgrade the template to Astro 7.4 and `@astrojs/react` 7. Astro 7 uses Vite 8 (Rolldown) and the Rust compiler, and it strips inter-element whitespace with JSX rules. This kit already spaces inline rows with flex `gap`, so the new default does not need `compressHTML: true`.
- Upgrade Tailwind CSS and `@tailwindcss/vite` to 4.3, which is the Vite plugin release Astro’s Tailwind example uses and which supports Vite 8.
- Upgrade MapLibre GL JS to 6.20. v6 is ESM-only, so the tactical map uses named imports, bundles the worker with Vite’s `?worker&url` query, and is included in `ssr.noExternal`.
- Update React, its type packages, and Framer Motion to the latest releases on their current major lines.

### Security

- MapLibre GL JS 6.20 includes the fix for [GHSA-jrc7-96c5-q579](https://github.com/advisories/GHSA-jrc7-96c5-q579) (XSS sanitizer bypass). Earlier 5.x and 6.x releases are affected.
- Transitive `esbuild` and `form-data` advisories are resolved in the lockfile.

### Added

- Open-source hygiene: `LICENSE` (MIT), `CONTRIBUTING.md`, and this changelog.
- Documentation under `docs/` (architecture, components, tokens/settings, third-party notes).
- Optional appearance presets (default, high-contrast, light) in settings and design tokens.
- `PUBLIC_FEATURE_INTEL_ML` and `PUBLIC_FEATURE_MAP` environment flags to disable heavy demo islands.
- Improved accessibility: focus-visible on primary nav, live regions for charts and intel mock UI, intel overlay motion aligned with `data-sf-animations`.

### Changed

- Require Node.js ≥ 22.23.4 so installs pick up the October 21, 2026 security releases (including CVE-2026-111497).
- Removed unused default Astro stub layout in favor of `ScifiLayout.astro` only.
