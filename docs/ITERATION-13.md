# Iteration 13: two more curated datasets (NEA eating establishments, marriages)

2026-11-30, checked around 09:21 Asia/Singapore.

## Delivered

- Registry extended 13 to 15 entries, each verified live once:
  - NEA List of Licensed Eating Establishments
    (d_227473e811b09731e64725f140b77697) - columns licensee_name,
    licence_number, premises_address, grade, demerit_points, suspension
    dates; 36687 rows at verification, always filter. Keyless via
    data.gov.sg.
  - SingStat Key Indicators On Marriages, Annual
    (d_2b2630e253fc45523fd4ce58baa7b668) - wide table, DataSeries plus one
    column per year 1961-2025; 15 rows at verification; use fields to
    project.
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
3. The workspace box had been reset again; the repo was re-cloned from
   GitHub before work started.

## Not done / next

- Confirm populated flood-alerts readings during an actual alert.
- More curated datasets as useful IDs surface (URA once token rules allow).
- OneMap population/themes once an owner-approved credential copy exists.
