# Marvel Addon for Stremio (v1.4.1)

An unofficial, configurable **Marvel catalog addon for Stremio**, hosted as static files on GitHub Pages. No Deno server, API keys, npm dependencies, or video streams required.

The catalog data is based on [joaogonp/addon-marvel](https://github.com/joaogonp/addon-marvel). Attribution and license details are preserved in [NOTICE-UPSTREAM.txt](NOTICE-UPSTREAM.txt). This addon is independent of the original developer's server, but the **weekly rebuild depends on the upstream GitHub repository being accessible**. If a rebuild fails, the previously published site remains available.

## Features

- MCU in chronological story order
- MCU in release order
- X-Men timeline
- Marvel movies, TV shows, and animation
- Interactive English configuration page: 7 toggles and 127 pre-generated combinations
- Stremio `movie` and `series` catalogs using IMDb identifiers, designed to work alongside your other Stremio addons
- Pagination (100 titles per page; `skip=100` and other routes)
- A web-based MCU watch-order guide showing movies and TV shows together
- **Road to Doomsday:** a curated list of 19 titles (15 movies and 4 TV series: WandaVision, Agatha All Along, VisionQuest, and Loki) presented in one combined watch order on the website, a regional theatrical release status panel, and an optional watched checklist saved locally in your browser
- Automatic weekly updates through GitHub Actions

**Note:** Stremio handles movies and TV shows as separate catalog types. The website displays the combined MCU timeline and Road to Doomsday watch guide, but Stremio presents separate movie and TV show rows. Ordering depends on the upstream data and may be incomplete or outdated. This addon does **not** provide streams, video files, subtitles, or links to watch copyrighted material.

## What's new in v1.4.1

**Doomsday visual refresh:** Extended the Doctor Doom-inspired emerald, smoke, and steel art direction across the entire website — including the main hero, navigation, catalog configuration panels, install buttons, MCU timeline cards, and footer. The Road to Doomsday watch order and its progress remain unchanged.

### Changes introduced in v1.4.0

**Avengers: Doomsday is now in cinemas in France.** The pre-release countdown has been replaced with a cinematic release-status panel. It shows **NOW IN CINEMAS** for France and automatically switches to the US release status, changing to **NOW IN CINEMAS** on December 18, 2026. The 19-title watch order, checked-title progress, Stremio catalogs, and installation URLs are unchanged.

### Changes introduced in v1.3.1

**Cache refresh fix:** The watchlist, MCU timeline, and source statistics now bypass stale browser caches. This corrects the issue where the website displayed the updated 19-title description while still showing the previous 16-title checklist. Your watched titles stay saved in the browser.

### Changes introduced in v1.3.0

**Road to Doomsday has been refreshed for November 2026.** The watchlist now includes **19 titles: 15 movies and 4 TV series**.

- **Agatha All Along (2024)** and **VisionQuest (2026)** follow *WandaVision* to complete the connected TV trilogy.
- **Spider-Man: Brand New Day (2026)** follows *Spider-Man: No Way Home*.
- The original Disney+ [Countdown to Doomsday](https://www.disneyplus.com/explore/articles/countdown-to-avengers-doomsday) recommends 15 titles. Our four additional picks (*WandaVision*, *Agatha All Along*, *VisionQuest*, *Brand New Day*) are **fan-curated additions**, not an official Marvel requirement.
- The website, movie catalog, series catalog, and watch-progress counters have all been updated; the Doom-green theme is preserved.
- Existing manifest URLs remain unchanged and watched-status checkmarks are retained on the same browser.

Read the full [changelog](CHANGELOG.md) for release history.

## Install in Stremio

1. Open **https://thespookiechaa.github.io/Marvel-Addon-for-Stremio/**.
2. Enable the collections you want.
3. Select **Install in Stremio**, or copy the generated manifest URL.
4. If needed, open **Stremio → Addons** and paste the URL into the addon installation field.

Original six collections (unchanged for existing installs): **https://thespookiechaa.github.io/Marvel-Addon-for-Stremio/manifest.json**

Road to Doomsday only (two Stremio catalog rows): **https://thespookiechaa.github.io/Marvel-Addon-for-Stremio/p/64/manifest.json**

All seven collections: **https://thespookiechaa.github.io/Marvel-Addon-for-Stremio/p/127/manifest.json**

Each other combination gets its own manifest at `p/<selection>/manifest.json`. The original six toggle bits are unchanged, and the new Road to Doomsday option uses bit 64. If you change your selection after installing, install the newly generated manifest as well.

## Local development on Windows

1. Install [Node.js 22 LTS or later](https://nodejs.org/).
2. Open PowerShell in the project folder.
3. Run `npm run build` to fetch and generate the full catalogs from GitHub.
4. Run `npm run preview`, then open **http://localhost:4173/**.
5. Run `npm test` to execute the automated checks (no Internet required for tests).

```powershell
npm run build
npm run preview
```

For offline local testing only, run `npm run build:demo`. **This creates a small sample catalog; do not deploy it as the full addon.**

## Deploy with GitHub Pages

This repository includes a GitHub Actions workflow to publish the generated files.

1. Keep the repository public, with its default branch named `main`.
2. Go to **Settings → Pages → Build and deployment → Source**, then choose **GitHub Actions**.
3. Open the **Actions** tab and run **Deploy Marvel Addon for Stremio**, or push a commit to `main`.
4. Check the deployment job for success and open **https://thespookiechaa.github.io/Marvel-Addon-for-Stremio/**.

The workflow runs on every push to `main` and once a week. GitHub Pages must be enabled for this repository.

## Project structure

- `scripts/build.mjs` — fetches upstream data and generates static Stremio catalogs
- `scripts/build.test.mjs` — automated tests
- `scripts/serve.mjs` — local preview server
- `site/index.html` — English configuration interface, unified watch guide, countdown and MCU timeline
- `data/road-to-doomsday.json` — curated 19-title Road to Doomsday order; movie/series entries and release dates
- `dist/road.json` — generated web watchlist (movies and TV shows mixed)
- `.github/workflows/pages.yml` — GitHub Pages CI/CD workflow
- `fixtures/catalogs.json` — sample data for local tests
- `dist/` — generated output, not committed to Git

Road to Doomsday is a **fan-curated watch guide**, not an official Marvel Studios required viewing order. The initial 15-title selection comes from [Disney+'s Countdown to Doomsday](https://www.disneyplus.com/explore/articles/countdown-to-avengers-doomsday), with four additional editorial picks: *WandaVision*, *Agatha All Along*, *VisionQuest* and *Spider-Man: Brand New Day*. Marvel identifies the first three as a connected trilogy ([Marvel's VisionQuest announcement](https://www.marvel.com/articles/tv-shows/marvel-television-visionquest-release-date)). The guide recommends *Loki* seasons 1 and 2; Stremio represents *Loki* as one series entry. The progress checklist stays on the visitor's browser and does not sync with Stremio.

## Limitations and acknowledgments

The upstream project owns and maintains the source listings. This builder does not use TMDb or OMDb to fill gaps. Movie and TV show names, posters, release years, and IMDb IDs come from the upstream data. Poster links may stop working, and some entries may be missing. No third-party API keys are included, extracted, or reused.

Localhost preview URLs are for development only. Use the public HTTPS GitHub Pages URL to install the addon across devices.

**Marvel, Disney, and Stremio are trademarks of their respective owners. This is an independent fan project and is not affiliated with or endorsed by them.**
