# Iteration 17: two more curated datasets (SingStat population)

2026-12-04, checked around 09:20 Asia/Singapore.

## Delivered

- Registry extended 21 to 23 entries, each verified live once:
  - SingStat Indicators On Population, Annual
    (d_3d227e5d9fdec73f3bcadce671c333a6) - wide table, DataSeries plus one
    column per year (79 fields); 29 rows at verification.
  - SingStat Total Population By Broad Age Group And Sex, At End June,
    Annual (d_6c26f6181f2e5dd62bf3210fa1029074) - wide table (72 fields);
    12 rows at verification.
- 25 tools total (registry content only; no new endpoints).

## Verification

- IDs taken from official data.gov.sg dataset pages.
- One limit-1 datastore_search per new ID, paced 4s apart, inside the 3/10s
  client cap. Both returned success. No 429 observed or provoked.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18. No SingStat stall.
- No dependencies, paid services, workflow files or secrets added.

## Findings and boundaries

1. Mailbox checked: no LTA correspondence.
2. OneMap untouched per the 2026-11-24 parent decision.

## Not done / next

- Confirm populated flood-alerts readings during an actual alert.
- More curated datasets (NParks tabular sets, URA once token rules allow).
