<p align="center"><img src="assets/banner.svg" width="100%" alt="opendata.maryland.gov: 7,866 API endpoints for AI agents. agentpopulation.com."></p>

# opendata.maryland.gov API endpoints

**7,866 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/opendata_maryland_gov_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 7,866.

Selection rule: rows of one service, `opendata.maryland.gov` (https://opendata.maryland.gov); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/opendata_maryland_gov_API_Endpoints_AgentPopulation_part01.csv.gz` | 7,866 |
| `data/opendata_maryland_gov_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/opendata_maryland_gov_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| opendata.maryland.gov | opendata.maryland.gov | 7,866 |

## Examples

- [Maryland\_Wallops\_Flight\_Facility\_Radar\_AOI](https://opendata.maryland.gov/resource/27eq-9fpe.json?$limit=5) · opendata.maryland.gov · 2026-12-16
- [MDOT/MVA Electric and Plug-in Hybrid Vehicle Registrations by County as of each](https://opendata.maryland.gov/api/v3/views/qtcv-n3tc/query.xml?accessType=DOWNLOAD) · opendata.maryland.gov · 2026-12-16
- [Higher Education - Private Four-Year](https://opendata.maryland.gov/api/v3/views/gx78-639q/query.xml?accessType=DOWNLOAD) · opendata.maryland.gov · 2026-12-16
- [Coastal Bays Horseshoe Crab Habitat](https://opendata.maryland.gov/api/v3/views/q7sr-ewyn/export.kml?accessType=DOWNLOAD) · opendata.maryland.gov · 2026-12-16
- [BRAC Zones](https://opendata.maryland.gov/api/v3/views/8rub-49up/export.kml?accessType=DOWNLOAD) · opendata.maryland.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 2,983, xml 2,582, csv 1,218, geojson 1,083.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
