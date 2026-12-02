# Iteration 15: two more curated datasets (IPOS trademarks, NEA hawker centres)

2026-12-02, checked around 09:23 Asia/Singapore.

## Delivered

- Registry extended 17 to 19 entries, each verified live once:
  - IPOS Trade Mark Applications (d_6145acb2130bf781165258e76a584383) -
    columns include applicationNumber, filingDate, applicationType,
    tradeMarkType, markStatus and status dates; 884929 rows at
    verification. Very large table; always filter and project fields.
    First IPOS dataset in the registry.
  - NEA List of Government Markets Hawker Centres
    (d_68a42f09f350881996d83f9cd73ab02f) - columns name_of_centre,
    location_of_centre, type_of_centre, owner, no_of_stalls,
    no_of_cooked_food_stalls, no_of_mkt_produce_stalls; 107 rows at
    verification.
- 25 tools total (registry content only; no new endpoints).

## Verification

- Dataset IDs taken from their official data.gov.sg dataset pages
  (web search of data.gov.sg, then the dataset page URLs).
- One bounded schema query (limit 1) per new ID on the official datastore
  route, paced 4s apart, inside the 3/10s client cap. Both returned HTTP
  200 with the expected fields. No 429 observed or provoked.
- `npm test`: 62/62 offline tests pass. `npm run test:live`: 18/18 checks
  pass; the known intermittent SingStat gateway stall (RATE-LIMITS.md) did
  not occur this run. No 429 observed or provoked.
- No dependencies, paid services, workflow files or secrets added.

## Findings and boundaries

1. Mailbox checked: no LTA correspondence.
2. OneMap untouched per the 2026-11-24 parent decision.
3. Workspace box intact this run; no re-clone needed.

## Not done / next

- Confirm populated flood-alerts readings during an actual alert.
- More curated datasets as useful IDs surface (URA once token rules allow).
