# Iteration 23: two more curated datasets (carbon monoxide, annual air pollution levels)

2026-12-10, checked around 08:59 Asia/Singapore.

## Delivered

- Registry extended 33 to 35 entries, each verified live once:
  - NEA Air Pollutant - Carbon Monoxide (Maximum 8-Hour Mean)
    (d_fdf8b7d640136ddd3bf461abf33d9b40) - columns year, co_max_8hour_mean;
    26 rows at verification.
  - SingStat Air Pollution Levels, Annual (d_8f5fa022cbda68494fa70e788600505b)
    - wide table: DataSeries plus one column per year; 10 rows at
    verification.
- 25 tools total (registry content only; no new endpoints).

## Verification

- IDs taken from official data.gov.sg dataset pages.
- One limit-1 datastore_search per new ID, paced 4s apart, inside the 3/10s
  client cap. Both returned success. No 429 observed or provoked.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in a single run,
  including the SingStat search check. One live run only.
- No dependencies, paid services, workflow files or secrets added.

## Findings and boundaries

1. Mailbox checked: no LTA correspondence (newsletters and unrelated
   signup/OTP mail only).
2. OneMap untouched per the 2026-11-24 parent decision.
3. NParks Heritage Trees (d_644ff187b6d14d6316f47284a4a6c81f) is NOT
   datastore-queryable: the datastore_search probe returned a bare headers
   payload with no result body (geospatial set, polygon/GeoJSON delivery).
   Not added; NParks geospatial sets are excluded from the tabular registry.

## Not done / next

- Remaining SingStat/MOH/PUB/MCCY tables and other agencies' tabular sets
  are candidates.
- URA datasets wait on token rules.
