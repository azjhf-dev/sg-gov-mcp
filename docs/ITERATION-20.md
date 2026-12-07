# Iteration 20: two more curated datasets (NO2 air pollutant, visits to places of interest)

2026-12-07, checked around 09:00 Asia/Singapore.

## Delivered

- Registry extended 27 to 29 entries, each verified live once:
  - NEA Air Pollutant - Nitrogen Dioxide (d_88dcbdd26f7adbb5a469491378abfedc) -
    columns year, nitrogen_dioxide_mean; 52 rows at verification.
  - SingStat Visits To Selected Places Of Interest, Quarterly
    (d_37734c512776b3cf6eb15a21d089db63) - wide table: DataSeries plus one
    column per quarter (e.g. 20101Q).
- 25 tools total (registry content only; no new endpoints).

## Verification

- IDs taken from official data.gov.sg dataset pages.
- One limit-1 datastore_search per new ID, paced 4s apart, inside the 3/10s
  client cap. Both returned success. No 429 observed or provoked.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in a single run -
  the SingStat search check passed this time (the prior misses were the
  known intermittent SingStat gateway stall, RATE-LIMITS.md). One live run
  only this iteration, per the corrected protocol. No 429.
- No dependencies, paid services, workflow files or secrets added.

## Findings and boundaries

1. Mailbox checked: no LTA correspondence (only newsletters and unrelated
   signup mail).
2. OneMap untouched per the 2026-11-24 parent decision.

## Not done / next

- NParks tabular sets and further SingStat/MOH/PUB/MCCY tables are
  candidates; geospatial NParks sets need a datastore check before use.
- URA datasets wait on token rules.
