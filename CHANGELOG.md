# Changelog

All notable changes to this project are documented in this file.

## [2.0.0] — 2026-12-31

### Added
- Structured `assets/` directory (`css/`, `js/`, `fonts/`, `icons/`, `images/`).
- Dedicated `tools/` directory with clean, semantic filenames for all 9 calculators.
- Interactive, luxury dark-gold `404.html` featuring:
  - Ambient golden starfield canvas (with reduced-motion support).
  - Rotating bilingual (English & Roman Urdu) humor messages.
  - Automatic smart-redirect banner for legacy `/calculator*.html` URLs.
  - Instant tool search and quick-jump chips.
  - Collapsible **Catch the Golden SD Orb** mini-game with saved high score.
  - Synced Dark/Light theme toggle.
- Working live search filter on `freetools.html`.
- Complete GitHub repository suite: `.gitignore`, `.gitattributes`, `.nojekyll`, `LICENSE` (MIT), `CONTRIBUTING.md`, `SECURITY.md`, `CHANGELOG.md`, and `.github/` issue & PR templates.
- Upgraded `README.md` with badges, live links, accurate directory tree, full tool directory, and deployment guides.

### Changed
- Renamed `calculator.html`–`calculator_8.html` to semantic filenames under `tools/`.
- Fixed generic `"Calculator"` card labels on `freetools.html` for **GXDiag Keyboard Tester** and **MS Sheet Calculator**, and updated **Circle Running MM Calculator** title.
- Updated all relative paths in `index.html`, `freetools.html`, `tools/*.html`, `assets/css/style.css`, `manifest.json`, and `sitemap.xml`.
- Added canonical links, missing favicon size declarations (`16x16`, `32x32`), and Open Graph metadata to `freetools.html`.

### Removed
- Duplicate PNG/ICO assets scattered in the repository root and `images/`.
- Typo duplicate file `abjad-logo.png.png`.
- Unused scratch file `favicon-head-snippet.txt`.

## [1.0.0] — 2026-11-16

### Added
- Initial release of Sheikh Daniyal Ansari's official portfolio website (`index.html`) with bilingual EN/UR RTL toggle and Dark/Light theme.
- Free Online Tools hub (`freetools.html`) with 9 specialized web calculators.
- PWA manifest (`manifest.json`), `robots.txt`, `sitemap.xml`, and local offline fonts.
