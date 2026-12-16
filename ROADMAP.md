# missionmischief-entertainment — Repo Roadmap & Handoff Notes

## What This Repo Is

Brand location data for Mission Mischief — entertainment venues.
Movie theaters, bowling alleys, and entertainment centers.
All "public venue chaos" missions live here.
Pulls from Overture Maps Places via AWS Athena. Serves via GitHub Pages.

Fetch URL:
```
https://mission-mischief.github.io/missionmischief-entertainment/data/entertainment.json
```

---

## Brands Covered

| Category | Brands |
|---|---|
| Movie Theater | AMC Theatres, Regal Cinemas, Cinemark, Marcus Theatres |
| Bowling / Entertainment | AMF Bowling, Lucky Strike, Main Event, Dave & Buster's |

---

## Missions That Use This Data

New missions unlocked by this data — none of the original 51 used these locations
but they're perfect chaos venues:

- Movie theater mission — sit in the wrong seat on purpose, apologize dramatically
  when asked to move, do it again
- Bowling mission — bowl with your non-dominant hand, celebrate every gutter ball
  like you just won the championship
- Dave & Buster's mission — challenge a complete stranger to air hockey,
  trash talk the entire time, lose on purpose

Confession templates:
```
#isatinthewrongseatat[LOCATION]threetimesandapologizeddramaticallyeachtime
#ibowledagutterat[LOCATION]andcelebratedlikeiwonthesuperbowl
#ichallengedastrangertoairhockeyat[LOCATION]andlostondpurpose
```

---

## Data Source

Overture Maps Places Dataset — same Athena setup as missionmischief-coffee.
See missionmischief-coffee ROADMAP.md for full Athena setup instructions.

**Note on entertainment venues:**
Overture coverage for entertainment venues is good for major chains.
Supplement with Overpass for independent bowling alleys and theaters:
```
node["leisure"="bowling_alley"](area.usa);
node["amenity"="cinema"](area.usa);
```

---

## Repo Structure

```
missionmischief-entertainment/
├── data/
│   └── entertainment.json
├── scripts/
│   ├── fetch-entertainment.js
│   └── supplement-venues.js    # Overpass supplement for independents
├── .github/
│   └── workflows/
│       └── refresh.yml
└── ROADMAP.md
```

---

## The Athena Query

```sql
SELECT
  id,
  names.primary AS name,
  brand.name AS brand,
  categories.primary AS category,
  addresses.list[1].element.freeform AS address,
  addresses.list[1].element.locality AS city,
  addresses.list[1].element.region AS state,
  addresses.list[1].element.postcode AS zip,
  ST_X(ST_GeomFromBinary(geometry)) AS lng,
  ST_Y(ST_GeomFromBinary(geometry)) AS lat,
  websites.list[1].element AS website,
  phones.list[1].element AS phone
FROM overture.release__2025_01_22.place
WHERE addresses.list[1].element.country = 'US'
AND brand.name IN (
  'AMC Theatres','Regal Cinemas','Cinemark','Marcus Theatres',
  'AMF Bowling','Lucky Strike','Main Event','Dave & Buster''s'
)
```

---

## Brand → Subtype Mapping

```js
const BRAND_SUBTYPES = {
  'AMC Theatres': 'theater',
  'Regal Cinemas': 'theater',
  'Cinemark': 'theater',
  'Marcus Theatres': 'theater',
  'AMF Bowling': 'bowling',
  'Lucky Strike': 'bowling',
  'Main Event': 'entertainment_center',
  'Dave & Buster\'s': 'entertainment_center'
};
```

---

## Output Schema

```json
{
  "id": "entertainment_ca_riverside_amc_001",
  "name": "AMC Theatres Tyler Galleria 16",
  "brand": "AMC Theatres",
  "type": "entertainment",
  "subtype": "theater",
  "address": "3770 Tyler St",
  "city": "Riverside",
  "state": "CA",
  "zip": "92503",
  "lat": 33.9534,
  "lng": -117.4089,
  "website": "https://www.amctheatres.com",
  "phone": "(951) 555-0144",
  "verified": false,
  "active": true,
  "flagged": false,
  "flagCount": 0,
  "ratingAvg": null,
  "ratingCount": 0,
  "overtureId": "08f2a100...",
  "lastUpdated": "2025-01-01"
}
```

---

## GitHub Action — .github/workflows/refresh.yml

```yaml
name: Refresh Entertainment Data

on:
  schedule:
    - cron: '0 7 1 */3 *'   # Quarterly — offset 5hrs from coffee repo
  workflow_dispatch:

jobs:
  refresh:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - name: Install dependencies
        run: npm install
      - name: Fetch entertainment locations from Overture
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          AWS_DEFAULT_REGION: us-east-1
          ATHENA_OUTPUT_BUCKET: ${{ secrets.ATHENA_OUTPUT_BUCKET }}
        run: node scripts/fetch-entertainment.js
      - name: Supplement with Overpass independents
        run: node scripts/supplement-venues.js
      - name: Commit updated data
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add data/entertainment.json
          git diff --staged --quiet || git commit -m "chore: refresh entertainment data $(date -u +%Y-%m-%d)"
          git push
```

---

## package.json

```json
{
  "name": "missionmischief-entertainment",
  "version": "1.0.0",
  "type": "module",
  "scripts": { "fetch": "node scripts/fetch-entertainment.js" },
  "dependencies": {
    "@aws-sdk/client-athena": "^3.0.0",
    "@aws-sdk/client-s3": "^3.0.0",
    "node-fetch": "^3.3.2"
  }
}
```

---

## First Run Checklist

- [ ] Athena connection already set up (shared from coffee repo)
- [ ] Create repo under mission-mischief org
- [ ] Enable GitHub Pages + `.nojekyll` + `_config.yml`
- [ ] `npm install` + `npm run fetch` locally
- [ ] Run supplement-venues.js for independents
- [ ] Commit and push `data/entertainment.json`
- [ ] Add GitHub Action
- [ ] Confirm live at GitHub Pages URL

---

## Status
- [ ] Repo created
- [ ] Initial data seeded
- [ ] Overpass supplement run
- [ ] GitHub Action running
- [ ] GitHub Pages live
