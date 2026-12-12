# Iteration 25: two more curated datasets (hospital admissions by sector, museums in roundtable)

2026-12-12, checked around 08:51 Asia/Singapore.

## Delivered

- Registry extended 37 to 39 entries, each verified live once:
  - MOH Hospital Admissions By Sector, Annual
    (d_a22337386e9598a83026564c73d2881d) - columns year, level_1, level_2,
    value; 240 rows at verification.
  - MCCY Number of Museums in Roundtable (d_24fa9e24034a569315a9aa8b68a82c97)
    - columns year, category, museums; 49 rows at verification.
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
   signup mail only).
2. OneMap untouched per the 2026-11-24 parent decision.
3. The sandbox copy of the repo was missing again; re-cloned from GitHub
   with the vault token (token file deleted, not stored in git config).

## Not done / next

- Remaining SingStat/PUB tables and other agencies' tabular sets are
  candidates.
- URA datasets wait on token rules.
