# Iteration 16: two more curated datasets (MOH infectious disease, PUB potable water)

2026-12-03, checked around 08:40 Asia/Singapore.

## Delivered

- Registry extended 19 to 21 entries, each verified live once:
  - MOH Weekly Infectious Disease Bulletin Cases
    (d_ca168b2cb763640d72c4600a68f9909e) - columns epi_week, disease,
    no._of_cases; 20070 rows at verification. First MOH dataset.
  - PUB Volume of Potable Water sold, Annual
    (d_cb1d25dd5cfde21bb9fa704af0e3a962) - columns year, category,
    sales_of_potable_water; 36 rows at verification.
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
- More curated datasets (URA once token rules allow).
