# Iteration 12: two more curated datasets (HDB median rent, graduate employment)

2026-11-29, checked around 08:54 Asia/Singapore.

## Delivered

- Registry extended 11 to 13 entries, each verified live once:
  - HDB Median Rent by Town and Flat Type (d_23000a00c52996c55106084ed0339566) -
    columns quarter, town, flat_type, median_rent (string; "na" when
    suppressed); 13461 rows at verification. Keyless via data.gov.sg.
  - MOE Graduate Employment Survey - NTU, NUS, SIT, SMU, SUSS & SUTD
    (d_3c55210de27fcccda2ed0c63fdd2b352) - columns year, university, school,
    degree, employment rates (overall, full-time permanent) and monthly
    salary statistics (basic/gross mean, median, 25th/75th percentile);
    1550 rows at verification.
- 25 tools total (registry content only; no new endpoints).

## Verification

- Dataset IDs taken from their official data.gov.sg dataset pages.
- One bounded schema query (limit 1) per new ID on the official datastore
  route, paced 4s apart, inside the 3/10s client cap.
- `npm test`: 62/62 offline tests pass. `npm run test:live`: 18/18 checks
  pass. No 429 observed or provoked.
- No dependencies, paid services, workflow files or secrets added.

## Findings and boundaries

1. Mailbox checked: no LTA correspondence.
2. OneMap untouched per the 2026-11-24 parent decision.
3. Workspace box intact this run; no re-clone needed.

## Not done / next

- Confirm populated flood-alerts readings during an actual alert.
- More curated datasets as useful IDs surface (URA once token rules allow).
- OneMap population/themes once an owner-approved credential copy exists.
