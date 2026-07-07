# Trinidad and Tobago Administrative Divisions / Trinidad and Tobago



## Overview

| Item | Details |
|------|---------|
| Municipality | 15 |
| Locality | 400 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-07-07 |
| Website | [openadmindata.org/tt](https://openadmindata.org/tt/) |
| API | [openadmindata.org/api/tt](https://openadmindata.org/api/tt/) |

## Browse by Municipality

| # | Municipality | Localitys | Link |
|---|----|----|------|
| 1 | Arima | 2 | [Browse](divisions/arima-tt30/) |
| 2 | Chaguanas | 10 | [Browse](divisions/chaguanas-tt40/) |
| 3 | Couva-Tabaquite-Talparo | 75 | [Browse](divisions/couva-tabaquite-talparo-tt36/) |
| 4 | Diego Martin | 20 | [Browse](divisions/diego-martin-tt31/) |
| 5 | Mayaro/Rio Claro | 17 | [Browse](divisions/mayaro-rio-claro-tt51/) |
| 6 | Penal-Debe | 18 | [Browse](divisions/penal-debe-tt72/) |
| 7 | Point Fortin | 2 | [Browse](divisions/point-fortin-tt80/) |
| 8 | Port of Spain | 13 | [Browse](divisions/port-of-spain-tt10/) |
| 9 | Princes Town | 36 | [Browse](divisions/princes-town-tt71/) |
| 10 | San Fernando | 10 | [Browse](divisions/san-fernando-tt20/) |
| 11 | San Juan-Laventille | 16 | [Browse](divisions/san-juan-laventille-tt32/) |
| 12 | Sangre Grande | 44 | [Browse](divisions/sangre-grande-tt61/) |
| 13 | Siparia | 26 | [Browse](divisions/siparia-tt81/) |
| 14 | Tobago | 74 | [Browse](divisions/tobago-tt90/) |
| 15 | Tunapuna/Piarco | 37 | [Browse](divisions/tunapuna-piarco-tt33/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-municipality.json](data/all-municipality.json) | JSON | All 15 municipality records |
| [all-locality.json](data/all-locality.json) | JSON | All 400 locality records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-1 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-municipality.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['locality']} localitys")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-municipality.json", "utf-8"));
console.log(`Total: ${data.length} municipalitys`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=municipality, 2=locality |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{municipality-slug}/
```

Localitys are listed inline in each municipality's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-municipality links
- [Per-municipality data](docs/llms-full/) — Full data by municipality

## Citation

```
Trinidad and Tobago Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/trinidad-and-tobago-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
