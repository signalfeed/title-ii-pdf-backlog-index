# Title II PDF Backlog Index

Automated measurements of PDF accessibility on the public websites of US cities with 50,000+ residents, ahead of their **April 26, 2027** ADA Title II compliance date (28 CFR part 35, subpart H: WCAG 2.1 Level AA, subject to the rule's exceptions).

Data as of 2026-11-26 (re-crawled with an improved crawler that follows document-viewer links). Full write-up: https://signalfeed.dev/title-ii-pdf-backlog-index.html

## Findings

- 303 of 657 targeted cities had a usable sample (20+ PDFs). The rest blocked automated visitors, host documents elsewhere, or had too few PDFs. They are reported as "insufficient sample", never as clean.
- 13,721 PDFs analyzed: **40.0% untagged** (no structure for screen readers), **14.1% scanned** image-only.
- **2 of 907** sampled PDFs passed veraPDF PDF/UA-1 validation.

States with the most PDFs analyzed:

| State | Cities measured | PDFs analyzed | Untagged |
|---|---|---|---|
| Florida | 36 | 1,662 | 27.5% |
| California | 33 | 1,435 | 39.6% |
| Texas | 31 | 1,367 | 49.3% |
| Michigan | 15 | 737 | 46.1% |
| New York | 15 | 722 | 47.8% |
| Washington | 14 | 682 | 36.2% |
| Massachusetts | 14 | 564 | 51.6% |
| North Carolina | 9 | 420 | 32.8% |
| Arizona | 7 | 387 | 42.1% |
| Connecticut | 10 | 383 | 35.2% |

## Counties and public universities (added 2026-11-20)

- **Counties of 50,000+:** 426 of 871 measured; 19,831 PDFs analyzed; **45.1% untagged**, 19.7% scanned; 10 of 1,276 passed veraPDF PDF/UA-1. State totals: `data/county-state-rollup.csv`. Page: https://signalfeed.dev/title-ii-pdf-backlog-counties.html
- **Public 4-year universities (5,000+ students, IPEDS 2024):** 251 of 501 measured (main websites only); 12,556 PDFs; **26.7% untagged**, 4.5% scanned; 9 of 752 passed. State totals: `data/university-state-rollup.csv`. Page: https://signalfeed.dev/title-ii-pdf-backlog-universities.html
- **New documents:** of sampled PDFs last modified in 2025 or 2026, 29.1% (cities), 32.7% (counties) and 19.7% (universities) were untagged.

## State government and special districts (added 2026-11-26)

- **State government sites** (.gov domains registered to states and territories in CISA's public .gov registry; 682 sites, 279 measured): 37.7% of 14,337 sampled PDFs untagged, 9.5% scanned, 3 of 835 passed veraPDF PDF/UA-1. Compliance date April 26, 2027. State rollup: `data/state-government-state-rollup.csv`.
- **Special districts** (transit, water, fire, park, library and similar; 873 sites, 481 measured): 40.0% of 24,680 sampled PDFs untagged, 19.0% scanned, 2 of 1,439 passed veraPDF PDF/UA-1. Compliance date April 26, 2028. State rollup: `data/special-district-state-rollup.csv`.

All five editions on one page: https://signalfeed.dev/title-ii-pdf-findings.html

## Files

- `data/state-rollup.csv`: measured cities, PDFs analyzed, % untagged and estimated pages failing basic checks, per state
- `data/national-summary.json`: national aggregates (cities)
- `data/county-state-rollup.csv`, `data/university-state-rollup.csv`: the same rollups for counties and universities

## Method

- **Targets:** US incorporated places with 50,000+ residents and an official website (P856) in Wikidata.
- **Crawler:** obeys robots.txt and crawl delays, at most 1 request per second per host (correction, Nov 27, 2026: crawl delays were capped at 10 seconds until then, affecting 53 of about 3,600 sites; the crawler now honors the full delay or skips the site), honest user agent (`SignalFeedReadinessBot/1.0`), never logs in, and stops at any bot challenge. It reads up to 150 pages plus sitemaps, then samples up to 60 PDFs per city.
- **Checks per PDF (PyMuPDF):** structure tree (tagged or not), document language, title, scanned/image-only pages, page count and modification date. A few files per city also get veraPDF PDF/UA-1 validation.
- **Estimates:** failing sampled pages are scaled to all PDF links found. A few very long documents can inflate a city's estimate. Cities that keep documents on other systems are undercounted.

## Limits

These are **automated signals, not a conformance evaluation**. An automated check can show that a PDF fails; it cannot show that a PDF conforms. The rule exempts archived web content and preexisting conventional electronic documents unless they are currently used to apply for, access or participate in a service. The estimates do not subtract exempt documents.

This repository publishes aggregates only. It doesn't name or rank individual cities.

## Per-city data

Per-city workbooks (for remediation firms, consultants and agencies) are sold at https://signalfeed.dev/title-ii-pdf-backlog-index.html. Cities can request their own row free, and send corrections, at aaron.signalfeed@gmail.com.

## License

Data in `data/`: CC BY 4.0. Please credit "SignalFeed.dev Title II PDF Backlog Index".
