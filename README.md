<p align="center"><img src="assets/banner.svg" width="100%" alt="Egypt: 2,048 API endpoints for AI agents. agentpopulation.com."></p>

# Egypt API endpoints

**2,048 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 20 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Egypt_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 2,048.

Selection rule: rows where `country` is `EG` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-17 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Egypt_API_Endpoints_AgentPopulation_part01.csv.gz` | 2,048 |
| `data/Egypt_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Egypt_API_Services_AgentPopulation.csv` | 20 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Esri North Africa (ArcGIS Online) | services5.arcgis.com | 517 |
| Universidad Tecnológica Indoamérica (ArcGIS Online) | services6.arcgis.com | 397 |
| ITI (ArcGIS Online) | services3.arcgis.com | 319 |
| EsriNA (ArcGIS Online) | services7.arcgis.com | 176 |
| IDSC (ArcGIS Online) | services8.arcgis.com | 169 |
| FURP- Cairo University (ArcGIS Online) | services7.arcgis.com | 104 |
| QSIT Portal (ArcGIS Online) | services1.arcgis.com | 74 |
| Esri NA Training (ArcGIS Online) | services7.arcgis.com | 63 |
| Trans Business for Trading and Distribution (ArcGIS Online) | services8.arcgis.com | 38 |
| VisionaTIG (ArcGIS Online) | services3.arcgis.com | 31 |

## Examples

- [Restrooms1](https://services7.arcgis.com/DuhpDAK2xiVkLqkl/arcgis/rest/services/Restrooms1/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri NA Training (ArcGIS Online) · 2026-12-17
- [CRUCES SG](https://services6.arcgis.com/RJixsEaPR8JqaVRk/arcgis/rest/services/REACTIVO_A20_TOPOGRAFIA_Y_GIS_CAICEDO/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Universidad Tecnológica Indoamérica (ArcGIS Online) · 2026-12-17
- [Points مشروعات قطاع تحسين البيئة](https://services5.arcgis.com/OesGQ9lCC4iHd7Hh/arcgis/rest/services/qenaa/FeatureServer/43/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri North Africa (ArcGIS Online) · 2026-12-19
- [schools](https://services3.arcgis.com/YhesYCzrdc1fSZZx/arcgis/rest/services/Egypt/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ITECHS (ArcGIS Online) · 2026-12-20
- [خريطة ليبيا](https://services7.arcgis.com/sy8ubXclKxZG7mNK/arcgis/rest/services/Natural/FeatureServer/8/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · EsriNA (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 2,048.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
