# Türkiye EPG

**A configurable XMLTV aggregation and channel-matching engine for Turkish television guides.**

[![Update EPG](https://github.com/erol-demirer/turkiye-epg/actions/workflows/update.yml/badge.svg)](https://github.com/erol-demirer/turkiye-epg/actions/workflows/update.yml)

[ Türkçe dokümantasyon ](README.tr.md) · [Build status](public/status.json) · [Channel matching report](public/matches.csv) · [Issues](https://github.com/erol-demirer/turkiye-epg/issues)

## Overview

Türkiye EPG addresses a common interoperability problem: television guide providers and IPTV playlists frequently identify the same channel using different names or identifiers. A single guide may also leave gaps in the programme schedule.

The project combines multiple XMLTV sources, maps their channels to the target playlist's existing `tvg-id` values and builds a unified guide. The core engine uses only the Python standard library. The repository also provides a local M3U metadata extractor, diagnostic reports, an optional IPTV-ORG collector, unit tests and automated publishing workflows.

This is a television programme metadata tool. It does not host or redistribute live television streams, provide subscriptions or grant access to paid channels.

## Guide coverage

The following is a historical snapshot of the generated report dated **13 December 2026, 21:32 UTC** (not a live guarantee):

| Metric | Value |
| --- | ---: |
| Configured target IDs | 125 |
| Target IDs with programme entries | 107 |
| Coverage by target ID | 85.6% |
| Programme entries | 16,474 |

Multiple target IDs can represent the same TV channel. Programme counts are not user or download statistics. See [status.json](public/status.json) for the latest committed coverage, source health and upcoming schedule information.

## Features

- Combines remote HTTPS and local XMLTV sources; reads plain XML and gzip-compressed feeds.
- Preserves target channel IDs for playlist interoperability.
- Matches using source-specific overrides, exact IDs, normalized names and unambiguous quality variants.
- Normalizes Turkish characters, common country prefixes and quality labels such as HD, FHD and 4K.
- Avoids guessing when multiple distinct channel candidates are ambiguous; can select a populated alternative when an exact ID has no programmes.
- Filters invalid time intervals, empty programme titles and known placeholder titles.
- Resolves overlapping programme entries by configurable source priority; lower-priority sources fill non-overlapping gaps.
- Reports source failures, per-channel coverage and programme availability over the next 24 and 48 hours.
- Preserves previously generated guides when the minimum programme threshold is not met.
- Exports XMLTV, compressed XMLTV and machine-readable diagnostic reports.
- Extracts channel identifiers and names from local M3U files without exporting stream URLs or account credentials.

## Architecture

```mermaid
flowchart TD
    A[Remote XMLTV feeds] --> C[XMLTV merge engine]
    B[Local XMLTV feeds] --> C
    U[Optional IPTV-ORG collector] --> B
    M[Local M3U playlist] --> X[Metadata extractor]
    X --> T[Target channel IDs]
    T --> C
    O[Source order and mapping overrides] --> C
    C --> V[Validate and match channels]
    V --> P[Merge by source priority]
    P --> E[XMLTV and gzip guide]
    P --> R[Coverage and matching reports]
    E --> G[GitHub Pages workflow]
    R --> G
```

The engine compares programme times in UTC and considers entries intersecting a window from five hours before generation to eight days ahead. Available schedules depend on the input feeds. It rewrites programme channel references to the target IDs, preserving the original programme metadata otherwise.

## Quick start

### Run locally

Requirements: Git and Python 3.10 or later (the CI workflow uses Python 3.12). The core engine requires no pip dependencies.

```bash
git clone https://github.com/erol-demirer/turkiye-epg.git
cd turkiye-epg
python scripts/engine.py
```

Successful builds write files into `public/`. Some configured sources may fail independently; inspect the reports before relying on the resulting guide.

To use a local XMLTV file instead of downloading remote feeds, use a file inside the repository or provide its absolute path:

```bash
python scripts/engine.py --offline-xml sample.xml --out local/output
```

Use a sample with current programme dates and matching target IDs. An old fixture may produce no usable programmes.

### Match your own playlist

Keep the original M3U file outside version control. Playlist URLs may contain private credentials.

```bash
python scripts/extract_targets.py /path/to/playlist.m3u --out config/targets.json --missing-out local/unnamed.json
python scripts/engine.py
```

On Windows, replace the example path with your local file path. The current extractor processes entries whose display names start with `TR:` (case-insensitive). Entries without a `tvg-id` are reported separately; repeated IDs are grouped under one target. Review exported names and IDs before committing them, since they may reveal private viewing preferences.

### Automated hosting

If you have permission to publish the guide data, fork the repository, keep `main` as the default branch and enable **Settings → Pages → Build and deployment → GitHub Actions**. Enable Actions on the fork if necessary, then run **Update Turkish EPG** manually. The Pages workflow deploys the `public/` directory after a successful update, or can be started manually.

Expected GitHub Pages endpoints (replace `USERNAME` and `REPOSITORY` with your own values):

```text
https://USERNAME.github.io/REPOSITORY/epg.xml.gz
https://USERNAME.github.io/REPOSITORY/epg.xml
```

These are deployment URL patterns, not a guarantee of an active public endpoint. If publication is not permitted, generate and serve the guide privately instead.

## Client integration

### TiviMate

Open **Settings → EPG → EPG sources → Add source**, enter the URL of your XMLTV or gzip file and associate the guide with the relevant playlist. For channels without matching IDs, use **Assign EPG** to select a guide channel manually.

### Xtream Codes-based playlists

The generated XMLTV preserves the IDs from `config/targets.json`, allowing clients to match guide channels against the corresponding playlist `tvg-id` values. Configure the external EPG URL in a compatible player. This project is not an Xtream Codes API server.

### Other clients

Clients that support external XMLTV guides may also be compatible. Use uncompressed XML when gzip is not supported. Compatibility with every player has not been independently tested.

## Configuration

| File | Purpose |
| --- | --- |
| `config/targets.json` | Target IDs and channel name aliases |
| `config/sources.json` | Ordered remote or local XMLTV sources; earlier entries have higher priority |
| `config/overrides.json` | Source-specific mappings from target IDs to one or more candidate source IDs |

Target format (illustrative example):

```json
{
  "channels": [
    {"id": "TRT1.tr", "names": ["TR: TRT 1 HD"]}
  ]
}
```

Example configuration for a local source:

```json
{
  "sources": [
    {"name": "local-guide", "path": "local/guide.xml"}
  ]
}
```

If that source uses a different identifier, an override may be defined as follows:

```json
{
  "local-guide": {
    "TRT1.tr": ["example.source.id"]
  }
}
```

Replace the illustrative source ID with an actual ID from the source guide. Local source paths may be absolute or relative to the repository root. Remote sources use `url` rather than `path` and must start with HTTPS.

### Engine options

| Option | Default / purpose |
| --- | --- |
| `--targets` | `config/targets.json` |
| `--sources` | `config/sources.json` |
| `--overrides` | `config/overrides.json` |
| `--out` | `public/` |
| `--offline-xml` | Use a single local XMLTV source |
| `--min-programmes` | `1`; fail without replacing the existing guide if fewer entries are generated |

Example custom build:

```bash
python scripts/engine.py --targets config/targets.json --sources config/sources.json --overrides config/overrides.json --out local/output --min-programmes 100
```

## Output files

| File | Purpose |
| --- | --- |
| `epg.xml` | Unified XMLTV guide |
| `epg.xml.gz` | Compressed guide |
| `status.json` | Source status, counts and channel coverage |
| `matches.csv` | Target-to-source matching diagnostics |
| `last_attempt.json` | Diagnostic report written when the minimum programme threshold is not met |

## Automated updates

The update workflow is scheduled at 00:17, 06:17, 12:17 and 18:17 UTC and supports manual execution. GitHub may delay scheduled runs. The workflow prepares Python and Node.js, attempts optional collection using the upstream IPTV-ORG EPG project, generates the merged guide, runs the test suite and commits changed output. The Pages workflow publishes `public/` after a successful update.

The collector is an integration with [iptv-org/epg](https://github.com/iptv-org/epg), not a replacement for that project. Its optional `TR_EPG_PROXY` configuration is read from the environment or a GitHub Actions secret; do not commit credentials. Collection is currently experimental and not required for generating a guide from working remote feeds.

## Data sources and attribution

The source configuration includes entries for IPTV-ORG-generated local guides, IPTV-EPG, Open EPG and EPGShare. See [sources.json](config/sources.json) for the configured list and [status.json](public/status.json) for observed availability. A configured source is not necessarily operational or authorized for redistribution.

Programme metadata and third-party tools remain subject to their respective terms, licenses and rights. Verify permission before publishing or redistributing data. No affiliation with the named broadcasters, service providers or client applications is implied.

## Testing

```bash
python -m unittest discover -s tests -v
```

The inspected engine tests cover name normalization, date handling, exact channel matching, ambiguous matches and XML parsing. Use synthetic fixtures rather than private playlists or credentials when adding regression tests.

## Known limitations and proposed roadmap

- Availability and accuracy depend on upstream feeds; full channel coverage is not guaranteed.
- Missing IDs or ambiguous matches may require manual configuration.
- The current optional collector has a known single-site iteration bug; its latest report shows failed collection attempts. The remote-feed merge can still succeed independently.
- Improve collector reliability and add regression tests for collection, source failures, placeholder filtering and overlapping programmes.
- Improve channel mapping and coverage diagnostics, and validate fresh schedule coverage before publication.
- Improve deployment documentation and reproducibility.

These roadmap items are proposals, not promises of delivery.

## Contributing

Report incorrect mappings, missing coverage or reproducible errors through [GitHub Issues](https://github.com/erol-demirer/turkiye-epg/issues). Include the affected target ID, source name, relevant timestamps and a minimal sanitized example. Do not include private M3U URLs, tokens or passwords.

For proposed changes, use a separate branch, keep the change focused, add relevant tests and run the test suite before submitting a pull request. Discuss new data sources and their usage permissions before integrating them.

## License

No explicit repository-wide open-source license was found during the documentation review. Public access to the repository does not by itself grant permission to reuse, modify or redistribute the code. Consult the maintainer for licensing terms. Third-party code and guide data have separate rights and terms.

## Maintainer

[Erol Demirer](https://github.com/erol-demirer) — project development and maintenance.
