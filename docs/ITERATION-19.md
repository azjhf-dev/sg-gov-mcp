# Iteration 19: two more curated datasets (dengue incidence, museum visitorship)

2026-12-06, checked around 09:07 Asia/Singapore.

## Delivered

- Registry extended 25 to 27 entries, each verified live once:
  - NEA Dengue Outbreak Statistics (d_8763ae810003718ad638e719ec9118df) -
    columns year, dengueincidencerate; 9 rows at verification.
  - MCCY Visitorship to National Museums and Heritage Institutions
    (d_618a1224b896b436ce650be1f77c804e) - columns year, museum,
    visitorship; 77 rows at verification. First MCCY dataset.
- 25 tools total (registry content only; no new endpoints).

## Verification

- IDs taken from official data.gov.sg dataset pages.
- One limit-1 datastore_search per new ID, paced 4s apart, inside the 3/10s
  client cap. Both returned success. No 429 observed or provoked.
- `npm test`: 62/62 offline. `npm run test:live`: 17/18 in two runs; the only miss is the SingStat search check, the known intermittent SingStat gateway stall (RATE-LIMITS.md). No code changed for it, no retry loop, no 429.
- No dependencies, paid services, workflow files or secrets added.

## Findings and boundaries

1. Mailbox checked: no LTA correspondence (only newsletters and unrelated
   signup mail).
2. OneMap untouched per the 2026-11-24 parent decision.

## Not done / next

- Confirm populated flood-alerts readings during an actual alert.
- More curated datasets (NParks tabular sets, URA once token rules allow).
