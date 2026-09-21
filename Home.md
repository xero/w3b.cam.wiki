# w3b.cam

[![MIT Licensed](https://img.shields.io/github/license/xero/w3b.cam?logo=wikiversity&logoColor=979da4&labelColor=262a2e&color=b1a268)](https://github.com/xero/w3b.cam/blob/main/LICENSE.txt)
[![Latest Test Suite](https://github.com/xero/w3b.cam/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/xero/w3b.cam/actions/workflows/test.yml)
[![Latest Deployment](https://img.shields.io/github/deployments/xero/w3b.cam/github-pages?logo=githubactions&logoColor=979da4&label=Pages%20Deployment&labelColor=262a2e)](https://github.com/xero/w3b.cam/actions/workflows/build.yml)
[![Latest Wiki Build](https://img.shields.io/badge/success-success?logo=gitbook&logoColor=979da4&labelColor=262a2e&label=Wiki%20Deployment)](https://github.com/xero/w3b.cam/wiki)
[![Powered by Bun](https://img.shields.io/badge/Bun-Bun?labelColor=262a2e&logo=bun&logoColor=f9f1e1&label=Powered%20by&color=e47ab4&link=https%3A%2F%2Fbun.js)](https://bun.com)

[![Preview](https://raw.githubusercontent.com/wiki/xero/w3b.cam/preview.png)](https://w3b.cam)

> Database and static website gallery generator of open webcams, with tool suites for fingerprinting, scraping, and manual cam hunting.

## Quick start

You need Bun 1.3 or newer and a Shodan API key. Full prerequisites are in [Setup](setup).

```sh
export SHODANTOKEN=your_api_key_here
bun install
bun scrape --pages 5   # fetch fresh cameras from Shodan
bun bake               # build the static site into ./out
bun serve              # view it at http://localhost:1337
```

Want the published public database? Pull it and edit locally instead:

```sh
bun sync --pull        # download the live database
bun dev                # serve it with right-click editing
bun sync --push        # publish your edits and redeploy
```

---

## Documentation

**[Setup](setup).** Requirements, install, and getting a database to work against.

**[Scraping](scraping).** `scrape` and `preflight`, the Shodan pipeline, and query credits.

**[Importing data](importing).** `import` for Shodan JSON, YouTube, MJPEG, and HLS, the `osiris` re-ingest, and the rate-limit controls.

**[Curation](curation).** Blacklist by IP, host, or image hash, remove, pin a card image, tag, feature, super-feature, geolocate, and purge.

**[Fingerprinting](fingerprinting).** Deriving each camera's make and model from its banner.

**[Database](database).** `initdb`, the `db-store` model, and moving the database with `sync` and `merge`.

**[Editing locally](editing-locally).** The pull, edit, publish loop with `bun dev`.

**[Building the site](building).** `bake` and `serve`, and how the static site is generated.

**[Testing](testing).** The unit, integration, and Playwright suite.

**[GitHub Actions](ci).** The CI workflows that scrape, curate, and deploy.

**[Internals](internals).** The data model, cross-cutting site features, and the project layout.

---

## Command reference

| Command | What it does | Guide |
| - | - | - |
| `bun initdb` | Create and seed an empty database | [Database](database#initdb) |
| `bun scrape` | Fetch cameras from the Shodan API | [Scraping](scraping#scrape) |
| `bun preflight` | CI credit precheck; spends nothing | [Scraping](scraping#preflight) |
| `bun import` | Ingest a non-scraped source (`--shodan` / `--youtube` / `--mjpeg` / `--hls`) | [Importing](importing) |
| `bun run osiris` | Re-ingest the Osiris feed dump | [Importing](importing#osiris) |
| `bun blacklist` / `bun unblacklist` | Block an IP, host, or image hash for good, or reverse it | [Curation](curation#blacklist) |
| `bun remove` | Delete a cam, stream, feed, or image without blacklisting it | [Curation](curation#remove) |
| `bun reorder` | Pin a host's card image to one port | [Curation](curation#reorder) |
| `bun tag` / `bun untag` | Attach or remove a tag | [Curation](curation#tag) |
| `bun feature` / `bun unfeature` | Add or remove a homepage featured pin | [Curation](curation#feature) |
| `bun superfeature` / `bun unsuperfeature` | Group feeds into a one-off event banner, or take a finished one down | [Curation](curation#superfeature) |
| `bun geo` | Set a YouTube stream's map coordinates | [Curation](curation#geo) |
| `bun purge` | Drop stored rows the ingest guards now refuse (RDP/VNC, GIF screenshots, decoy banners) | [Curation](curation#purge) |
| `bun fingerprint` | Backfill camera make and model labels | [Fingerprinting](fingerprinting) |
| `bun sync` | Pull, push, or merge with the `db-store` release | [Database](database#sync) |
| `bun merge` | Merge new cams from one database into another | [Database](database#merge) |
| `bun bake` | Build the static site into `out/` | [Building](building#bake) |
| `bun serve` | Host `out/` locally | [Building](building#serve) |
| `bun dev` | Serve with right-click editing | [Editing locally](editing-locally#bun-dev) |
| `bun test` / `bun test:e2e` | Run the test suite | [Testing](testing) |
| `bun typecheck` | Type-check with `tsc --noEmit` | [Testing](testing) |
