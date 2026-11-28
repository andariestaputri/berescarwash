# Changelog

All notable changes to Beres! Car Wash are documented here.

Dates use the Asia/Jakarta timezone, based on the original GitHub commit timestamps.

## [Unreleased]

### Added
- Added the Sentry Browser SDK loader to `index.html` on the `integration/sentry-browser` branch for client-side error monitoring. This is not active in production until the branch is merged and deployed.
- Added Anti-Slop Audit 002 at `anti-slop/audit-002-2026-11-29.md`; audit findings are pending user approval and no application code was changed.

## [1.5] - 2026-01-15

### Changed
- Increased service-card slideshow height from 180px to 280px.
- Increased the modal image slideshow height from 220px to 360px and adjusted its spacing, rounded corners, separator, and gradient transition.
- Introduced a `.modal-main-content` wrapper in the Car Care modal and refined spacing around modal headings, tabs, price lists, and comparison tables.

## [1.4] - 2025-12-20

### Changed
- Refactored tab switching for modal, testimonial, and location tabs into reusable helper functions.
- Consolidated the light color-scheme declaration into the existing `html` base rule in the stylesheet.

## [1.3] - 2025-12-20

### Changed
- Added `color-scheme: light !important` to keep the site in a light color scheme.

## [1.2] - 2025-12-19

### Added
- Added and updated service photography, including additional motorcycle-care images.
- Added mobile swipe navigation to the video lightbox.

### Changed
- Updated canonical, Open Graph, Twitter Card, and structured-data URLs from the former custom domain to `https://berescarwash.vercel.app/`.
- Replaced the Elfsight embed with the SociableKit Instagram feed widget.
- Updated service-card and modal imagery and revised image alternative text.
- Improved mobile navigation by locking background scrolling while the menu is open.
- Corrected the active-section navigation offset and refined responsive spacing and sizing.

## [Initial Release] - 2025-12-18

### Added
- Published the initial static Beres! Car Wash website, including its core service, location, gallery, testimonial, and contact content, with responsive styling and interactive modals and media elements.

## Pending / Not Merged

- Vercel Speed Insights implementation was documented in [GitHub PR #1](https://github.com/andariestaputri/berescarwash/pull/1). The PR remains open and unmerged, so it is not listed as a released change.
