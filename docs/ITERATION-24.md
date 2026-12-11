# Iteration 24: two more curated datasets (museum roundtable visitorship, hospital admissions)

2026-12-11, checked around 08:43 Asia/Singapore.

## Delivered

- Registry extended 35 to 37 entries, each verified live once:
  - MCCY Museum Roundtable Visitorship (d_1f6d061bf20168bee045aa70e48b3136)
    - columns year, visitorship; 7 rows at verification.
  - MOH Hospital Admissions And Public Sector Outpatient Attendances,
    Annual (d_a5267c58f60b20f8e04576261abfac93) - columns year, level_1,
    value; 320 rows at verification.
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

## Not done / next

- Remaining SingStat/MOH/PUB/MCCY tables and other agencies' tabular sets
  are candidates (e.g. MOH Hospital Admissions By Sector, MCCY Number of
  Museums in Roundtable).
- URA datasets wait on token rules.
