# Iteration 14: two more curated datasets (births/fertility, transport ridership)

2026-12-01, checked around 08:52 Asia/Singapore.

## Delivered

- Registry extended 15 to 17 entries, each verified live once:
  - SingStat Births And Fertility Rates, Annual
    (d_e39eeaeadb571c0d0725ef1eec48d166) - wide table, DataSeries plus one
    column per year (68 fields); 17 rows at verification; use fields to
    project.
  - LTA Public Transport Utilisation - Average Public Transport Ridership
    (d_75248cf2fbf340de6a746dc91ec9223c) - columns year, mode, ridership;
    90 rows at verification. Keyless via data.gov.sg; no DataMall key
    needed.
- 25 tools total (registry content only; no new endpoints).

## Verification

- Dataset IDs taken from their official data.gov.sg dataset pages.
- One bounded schema query (limit 1) per new ID on the official datastore
  route, paced 4s apart, inside the 3/10s client cap.
- `npm test`: 62/62 offline tests pass. `npm run test:live`: 17/18 checks
  pass; the only miss is the SingStat search check, which hit the known
  intermittent SingStat gateway stall (documented in RATE-LIMITS.md; a direct
  curl of the same search returned HTTP 200 with the expected record after
  ~16s). Not caused by this change; no code changed for it. No 429 observed
  or provoked.
- No dependencies, paid services, workflow files or secrets added.

## Findings and boundaries

1. Mailbox checked: no LTA correspondence.
2. OneMap untouched per the 2026-11-24 parent decision.
3. Workspace box intact this run; no re-clone needed.

## Not done / next

- Confirm populated flood-alerts readings during an actual alert.
- More curated datasets as useful IDs surface (URA once token rules allow).
- OneMap population/themes once an owner-approved credential copy exists.
