# entertainment

Standalone data repo for [Mission Mischief](https://missionmischief.online) — a community discovery game that sends players on real-world missions at real nearby locations.

Covers movie theaters, bowling alleys, and entertainment centers across the US.

**Live data:** https://mission-mischief.github.io/entertainment/data/entertainment.json

**Records:** <!-- RECORD_COUNT_START -->3116<!-- RECORD_COUNT_END -->

---

## Schema

```json
{
  "id": "entertainment_nh_newington_regal_cinemas_32eabf",
  "name": "Regal Fox Run",
  "brand": "Regal Cinemas",
  "type": "entertainment",
  "subtype": "theater",
  "address": "45 Gosling Road",
  "city": "Newington",
  "state": "NH",
  "zip": "03801",
  "lat": 43.0913,
  "lng": -70.8008,
  "phone": null,
  "website": "https://www.regmovies.com/...",
  "hasEvents": false,
  "overtureId": "d75bc0e2-f993-4c93-975c-e01ddd32eabf",
  "lastUpdated": "2025-01-06"
}
```

| Field | Type | Notes |
|---|---|---|
| `id` | string | `entertainment_{state}_{city}_{brand}_{suffix}` |
| `name` | string | |
| `brand` | string | Chain brand name |
| `type` | string | Always `entertainment` |
| `subtype` | string | `theater`, `bowling`, or `entertainment_center` |
| `address` | string\|null | |
| `city` | string\|null | |
| `state` | string\|null | |
| `zip` | string\|null | |
| `lat` | number | |
| `lng` | number | |
| `phone` | string\|null | |
| `website` | string\|null | |
| `hasEvents` | boolean | Always `false` |
| `overtureId` | string\|null | Overture Maps place ID |
| `lastUpdated` | string | ISO date |

> Future fields to consider: `verified`, `active`, `flagged`, `flagCount`, `ratingAvg`, `ratingCount` — for moderation and user ratings once that system is built.

---

## Brands

| Subtype | Brands |
|---|---|
| `theater` | AMC Theatres, Regal Cinemas, Cinemark, Marcus Theatres |
| `bowling` | AMF Bowling, Lucky Strike |
| `entertainment_center` | Main Event, Dave & Buster's |

---

## Refresh schedule

GitHub Action runs quarterly. Validates ≥ 2,500 records before committing.

---

## Data source

Location data sourced from the **Overture Maps Foundation Places dataset** via **AWS Athena**, supplemented with independent venues from **OpenStreetMap** via Overpass API.

> Overture Maps Foundation — [CDLA Permissive 2.0](https://cdla.dev/permissive-2-0/)
> © OpenStreetMap contributors — [ODbL](https://opendatacommons.org/licenses/odbl/)

---

## License

MIT © 2026 Loyal9 LLC
