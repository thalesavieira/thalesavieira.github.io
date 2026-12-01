# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A single-file, dependency-free interactive dashboard (`painel_dados_world_cargo.html`, ~250 KB) branded with the World Cargo visual identity. No build, package manager, lint, or tests — open the HTML file in a browser to run it. Not a git repository.

- `drinks.csv` — source data (FiveThirtyEight / WHO 2010): `country, beer_servings, spirit_servings, wine_servings, total_litres_of_pure_alcohol`.
- `api_ibge.txt` — base URL of the IBGE Names API (`https://servicodados.ibge.gov.br/api/v2/censos/nomes/`) used by the second tab.

## Architecture of the HTML file

- **CSS** (top `<style>`): World Cargo design tokens as `--wc-*` custom properties on `:root` (purple `#54179E`/`#8338EC`, green accents, Poppins font, pill buttons). Reuse these tokens rather than hard-coding colors. For new branded material, the `identidade-visual-world-cargo` skill has the full guideline.
- **Two views** switched by `.tab[data-view]`: `alcool` (alcohol consumption) and `nomes` (Brazilian name frequency by decade). The animated tab indicator is `placeInk()`.
- **Embedded data**: `const DATA = {...}` is a large inline JSON containing `rows` (per country: `a2` ISO code, `pt`/`en` names, `b`/`s`/`w`/`t` = beer/spirit/wine servings & total litres, `d` = SVG map path, optional `dot` for tiny countries), plus `grat` (graticule) and `nodata` paths. The CSV is not read at runtime — if `drinks.csv` changes, `DATA.rows` must be regenerated to match.
- **Alcohol view**: choropleth SVG map (`paintMap`, `thresholds`/`binOf`/`colorOf`, `buildLegend`, zoom/pan via `zoomAt`/`clampZ`), filters, ranking (`buildRank`), KPIs, correlation matrix + scatter (`pearson`, `buildMatrix`, `drawScatter`), auto-generated insights (`buildInsights`). Helpers: `el()` creates SVG/HTML elements, `showTip/moveTip/hideTip` for tooltips.
- **Names view**: live `fetch` to the IBGE API via `apiGet()` (12 s timeout, retries) and `fetchName()` (results memoized in `cache`, mapped onto `PERIODS` decades). `EMBED` detects iframes, where the API call may be blocked; `apiErrMsg()` shows a retry button.
- **i18n**: `I18N.pt` / `I18N.en` string tables, `t(key)` lookup, `LANG` global, `applyLang()` re-renders. Every user-facing string must be added to both languages. Number formatting goes through `fmt`/`fmtC` (locale-aware).

## Notes

- UI text and code identifiers are mostly Portuguese.
- Read the file with PowerShell using `-Encoding UTF8`; the default ANSI read garbles accents (e.g. `Â·`).
