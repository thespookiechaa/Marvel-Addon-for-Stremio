# Changelog

Notable updates to **Marvel Addon for Stremio**. The addon is an independent, unofficial fan project.

## [1.4.1] — 2026-12-16

### Visual refresh
- Extended the Doctor Doom-inspired emerald, smoke, and weathered-steel visual identity across the entire addon website.
- Restyled the main hero, navigation, collection configuration panels, install actions, MCU timeline cards, and footer.
- Preserved the Road to Doomsday watch order, checked-title progress, catalog data, manifest IDs, and installation links.

## [1.4.0] — 2026-12-16

### Updated for the theatrical release
- Replaced the pre-release countdown with a **NOW IN CINEMAS** event panel for the French theatrical premiere of *Avengers: Doomsday*.
- Retained a France / US region switch; the status automatically changes to **NOW IN CINEMAS** when each region reaches its official release date (France: December 16; US: December 18, 2026).
- Updated the page's event copy and metadata while preserving the Doctor Doom-inspired emerald-and-steel art direction.
- Preserved the 19-title watch order, local watched progress, Stremio catalog IDs, and all installation URLs.

## [1.3.1] — 2026-11-13

### Fixed
- Prevented the Road to Doomsday watchlist from displaying stale 16-title data after the 19-title v1.3.0 update.
- Added versioned, no-store fetching for `road.json`, `stats.json`, and `timeline.json`, so browser caches cannot mask new content.
- Preserved checked titles using the existing IMDb-based browser storage; users who watched all 16 previous titles will now see **16 / 19 watched**.
- Updated the displayed version and automatic tests while keeping all Stremio manifest addresses unchanged.

## [1.3.0] — 2026-11-13

### Road to Doomsday watchlist refresh
- Added **Agatha All Along** (2024), continuing after *WandaVision*.
- Added **VisionQuest** (2026), completing Marvel's *WandaVision* / *Agatha All Along* / *VisionQuest* trilogy.
- Added **Spider-Man: Brand New Day** (2026), immediately after *Spider-Man: No Way Home*.
- Updated to **19 titles**: **15 movies** and **4 TV shows**.
- Updated catalog metadata, web progress counters, documentation, and offline build tests.

### Editorial note
The Disney+ [Countdown to Doomsday](https://www.disneyplus.com/explore/articles/countdown-to-avengers-doomsday) recommends 15 titles. Our watchlist contains the 15 Disney+ selections plus four **unofficial curated additions**: *WandaVision*, *Agatha All Along*, *VisionQuest*, and *Spider-Man: Brand New Day*. This list is not the official Marvel Studios viewing order.

### Compatibility
- All existing manifest URLs, identifiers, catalog IDs, and six pre-existing collections remain unchanged.
- The browser watch-progress record is retained, keyed by IMDb ID.
- Road to Doomsday's two Stremio catalog rows update automatically after the GitHub Pages build. Stremio may need a refresh to retrieve the new static data.
- Website: https://thespookiechaa.github.io/Marvel-Addon-for-Stremio/#road-to-doomsday
- Road-only manifest: https://thespookiechaa.github.io/Marvel-Addon-for-Stremio/p/64/manifest.json

## [1.2.0] — 2026-10-23

### Added
- **WandaVision (2021)** in the **Road to Doomsday** watch order, immediately after *Avengers: Endgame* and before *Loki*.
- Road to Doomsday now includes **16 titles: 14 movies and 2 TV series**.
- Both **WandaVision** and **Loki** are available in the Road to Doomsday series catalog within Stremio.
- Extended automated tests for the new watch order, series catalog contents, and live site text.

### Updated
- Site headline, title count, and watchlist progress indicators.
- Addon manifest version and package version to **1.2.0**.
- Browser stylesheet cache marker for the existing Doom-inspired green and metal design.
- English documentation and GitHub release notes.

### Compatibility
- **No reinstall required to keep using the same catalog selection URLs.** The original catalog and manifest addresses are preserved.
- **Road to Doomsday only:** https://thespookiechaa.github.io/Marvel-Addon-for-Stremio/p/64/manifest.json
- **All seven collections:** https://thespookiechaa.github.io/Marvel-Addon-for-Stremio/p/127/manifest.json
- The website displays a combined movie/series watchlist, while Stremio displays one movie row and one TV series row due to Stremio's catalog type requirements.
- Watched-title progress is stored in the browser using IMDb identifiers; marking existing items as watched is retained across this update.

## [1.1.0] — 2026-10-23

- Introduced the **Road to Doomsday** curated watchlist and theater release countdown for France and the United States.
- Added a mixed-format watchlist on the website and separate compatible Stremio movie and series catalogs.
- Added locally saved watched-title progress and the green, metallic Doom-themed event interface.
- Expanded configuration options to **7 collections and 127 combinations**.

## [1.0.1] — 2026-10-23

- Translated the configuration website, addon catalog titles, descriptions, and project documentation into English.
