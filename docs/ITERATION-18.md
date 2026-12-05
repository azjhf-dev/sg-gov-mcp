# Iteration 18: two more curated datasets (air quality, waste and recycling)

2026-12-05, checked around 08:35 Asia/Singapore.

## Delivered

- Registry extended 23 to 25 entries, each verified live once:
  - SingStat Air Quality, Annual (d_b733fb074ed97f4d322525467b0fa457) -
    wide table, DataSeries plus one column per year (21 fields); 3 rows at
    verification.
  - NEA Waste Disposed Of And Recycled, Annual
    (d_96d95bfc9867daa138a451950dc7cc4e) - columns year, waste_disposed_of,
    waste_recycled; 15 rows at verification.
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
3. The workspace copy of the repo was missing; re-cloned from GitHub at
   bc5eb3b using the vault token via a request header, so the token never
   entered the git config. Token file deleted.

## Not done / next

- Confirm populated flood-alerts readings during an actual alert.
- More curated datasets (NParks tabular sets, URA once token rules allow).
