<div align="center">

# Nuvio-Lite

**A curated QuickJS plugin library for Nuvio Mobile, Desktop, and TV.**

[![35 providers](https://img.shields.io/badge/Providers-35-059669?style=flat-square)](manifest.json)
[![QuickJS runtime](https://img.shields.io/badge/Runtime-QuickJS-2563eb?style=flat-square)](REPORT.md)
[![No backend required](https://img.shields.io/badge/Setup-Client%20only-7c3aed?style=flat-square)](#install)

[Install](#install) · [Providers](#providers) · [Companion addons](#companion-addons) · [Upstream sources](#upstream-sources) · [Testing](#testing)

</div>

## Install

1. Open **Nuvio → Settings → Plugins → Add Repository**.
2. Paste the stable repository URL.

   ```text
   https://raw.githubusercontent.com/Shreesh-o/nuvio-lite/main/manifest.json
   ```

3. Select **Refresh / Sync**, then enable the providers you want to use.

> [!NOTE]
> The plugins run inside Nuvio's QuickJS runtime. Setup needs no separate server, Docker container, or Debrid account. Stream availability depends on the provider and your network.

## Providers

The [manifest](manifest.json) lists all 35 plugins in repository order. Language codes show what each provider declares. The Nuvio client and its grouping settings determine search and display order.

### First 12 in the manifest

| # | Provider | Version | Media types | Languages |
| ---: | --- | --- | --- | --- |
| 1 | [4KHDHub](providers/4khdhub.js) | `1.0.3` | `movie`, `tv` | `en` |
| 2 | [Bingr Multi-Source](providers/bingr.js) | `1.6.1` | `movie`, `tv` | `en`, `ja`, `hi`, `multi` |
| 3 | [Vidlink](providers/vidlink.js) | `1.0.1` | `movie`, `tv` | `en` |
| 4 | [NetMirror (Net77)](providers/net77.js) | `1.6.1` | `movie`, `tv` | `en`, `hi`, `ta`, `te`, `es`, `fr`, `de`, `ja`, `multi` |
| 5 | [Dahmermovies](providers/dahmermovies.js) | `1.0.0` | `movie`, `tv` | `en` |
| 6 | [Movy](providers/movy.js) | `1.0.4` | `movie`, `tv` | `en` |
| 7 | [HDHub4u](providers/hdhub4u.js) | `1.1.0` | `movie`, `tv` | `en`, `hi` |
| 8 | [UHDMovies](providers/uhdmovies.js) | `1.2.1` | `movie`, `tv` | `en` |
| 9 | [🏰 Castle VIP Streams](providers/castle.js) | `1.6.2` | `movie`, `tv` | `hi`, `en`, `ta`, `te` |
| 10 | [RedFlix](providers/redflix.js) | `1.0.1` | `movie`, `tv` | `en` |
| 11 | [MovieBlast](providers/movieblast.js) | `1.0.0` | `movie`, `tv` | `te`, `hi`, `en` |
| 12 | [7Movies](providers/7movies.js) | `1.0.6` | `movie`, `tv` | `en` |

<details>
<summary><strong>Show the other 23 providers</strong></summary>

| # | Provider | Version | Media types | Languages |
| ---: | --- | --- | --- | --- |
| 13 | [CineJoy](providers/cinejoy.js) | `1.0.9` | `movie`, `tv` | `en`, `hi` |
| 14 | [Moviesmod](providers/moviesmod.js) | `1.0.0` | `movie`, `tv` | `en` |
| 15 | [MoviesDrive](providers/moviesdrive.js) | `1.0.1` | `movie`, `tv`, `series` | `en`, `hi` |
| 16 | [VegaMovies](providers/vegamovies.js) | `1.0.1` | `movie`, `tv`, `series` | `en`, `hi` |
| 17 | [HindMovie](providers/hindmovie.js) | `1.0.0` | `movie`, `tv`, `series` | `en`, `hi` |
| 18 | [MoviesHunt](providers/movieshunt.js) | `1.0.1` | `movie`, `tv`, `series` | `en`, `hi`, `ta`, `te` |
| 19 | [ZinkMovies](providers/zinkmovies.js) | `1.0.1` | `movie`, `tv`, `series` | `en`, `hi`, `ta`, `te`, `bn` |
| 20 | [XDmovies](providers/xdmovies.js) | `1.0.0` | `movie`, `tv` | `en`, `hi` |
| 21 | [Movies4u](providers/movies4u.js) | `1.0.1` | `movie` | `en`, `ta`, `hi` |
| 22 | [PlayIMDb](providers/playimdb.js) | `1.0.0` | `movie`, `tv`, `series` | `en` |
| 23 | [Kisskh](providers/kisskh.js) | `1.0.1` | `movie`, `tv` | `en`, `id` |
| 24 | [BiaVox](providers/biavox.js) | `1.0.0` | `movie` | `en`, `fr` |
| 25 | [ToonHub](providers/toonhub.js) | `1.0.0` | `movie`, `tv` | `hi`, `en` |
| 26 | [Animelok](providers/animelok.js) | `1.0.0` | `tv`, `movie` | `hi`, `ta`, `te`, `ml`, `en`, `ja` |
| 27 | [Reanime](providers/reanime.js) | `1.0.0` | `movie`, `tv` | `en` |
| 28 | [Animetsu](providers/animetsu.js) | `1.0.0` | `movie`, `tv` | `en`, `ja` |
| 29 | [AnikotoTV](providers/anikototv.js) | `1.0.5` | `movie`, `tv` | `en`, `ja` |
| 30 | [Tamilblasters](providers/tamilblasters.js) | `1.0.1` | `movie`, `tv` | `ta`, `en` |
| 31 | [Isaidub](providers/isaidub.js) | `1.0.0` | `movie`, `tv` | `ta`, `en` |
| 32 | [Tamilian](providers/tamilian.js) | `1.0.0` | `movie` | `ta`, `en` |
| 33 | [Moviesda](providers/moviesda.js) | `1.0.0` | `movie` | `ta`, `en` |
| 34 | [Cinevibe](providers/cinevibe.js) | `1.0.0` | `movie`, `tv` | `en` |
| 35 | [HDFilme](providers/hdfilme.js) | `1.0.0` | `movie`, `tv`, `series` | `de` |

</details>

## Companion addons

Nuvio also accepts Stremio HTTP addons under **Settings → Addons**. These are optional examples for subtitles, catalogs, and additional sources.

| Addon | Role | Manifest |
| --- | --- | --- |
| DesiFlix HTTP | Hindi and English streams | [Open manifest](https://manifest.desitvhub.eu.org/manifest.json) |
| OpenSubtitles v3 | Multilingual subtitles | [Open manifest](https://opensubtitles-v3.strem.io/manifest.json) |
| IndiaStreams | Indian streaming catalogs | [Open manifest](https://indiastreams.rdata.in/manifest.json) |
| TMDB Addon | Browse by language, year, and popularity | [Open manifest](https://tmdb.elfhosted.com/manifest.json) |
| Streaming Catalogs | Platform-specific catalog rows | [Open manifest](https://7a82163c306e-stremio-netflix-catalog-addon.baby-beamup.club/manifest.json) |

## Upstream sources

| Source | What to use it for |
| --- | --- |
| [All-in-One-Nuvio](https://github.com/NuvioPlugin/All-in-One-Nuvio) | Compare provider implementations and trace changes to a specific commit. |
| [Nuvio Plugins Library](https://nuvioplugins.com/) | Find repository manifests and related provider implementations. |
| [Nuvio Plugin Library](https://nuvioplugin.com/) | Cross-check repository listings and manifest links. |

**4KHDHub 1.0.3** adapts the HbLinks support from [All-in-One-Nuvio commit `3f09a6f`](https://github.com/NuvioPlugin/All-in-One-Nuvio/commit/3f09a6ff4360498895e622877af7a32212f75038). Nuvio-Lite tries the existing HubCloud route first and uses HbLinks if that route returns no streams. The regression tests cover direct links, a working HubCloud route, and nested links for the requested episode.

For future updates, compare the actual JavaScript at a pinned upstream commit, check for local fixes, and test the changed behavior and existing movie or episode paths before updating the provider version in the manifest.

## Testing

From the repo root, run the syntax checks and the fixture-based matching suite with Node.js.

```sh
for provider in providers/*.js; do node --check "$provider" || exit 1; done
node harness/test_match_integrity.mjs
```

The fixture suite exercises provider behavior with mocked responses. Live playback depends on the provider and client.

<details>
<summary><strong>Try a checkout on your local network</strong></summary>

Run `python3 -m http.server 3000` from the repo root. On a device connected to the same network, add `http://<your-lan-ip>:3000/manifest.json` under **Settings → Plugins**.

</details>

<details>
<summary><strong>Audit reports and datasets</strong></summary>

- [Runtime compatibility and architecture audit](REPORT.md)
- [Stream metadata and episode verification audit](METADATA_AUDIT_REPORT.md)
- [Provider audit results](results.csv) and [architecture benchmarks](results_architectures.csv)
- [Sandbox compatibility harness](harness/run_phase2.mjs) and [media metadata fixture results](audit/audit_results.json)

</details>
