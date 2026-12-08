# Iteration 21: two more curated datasets (PM2.5, annual visits to places of interest)

2026-12-08, checked around 09:15 Asia/Singapore.

## Delivered

- Registry extended 29 to 31 entries, each verified live once:
  - NEA Air Pollutant - Particulate Matter PM2.5
    (d_397fe8de643aea9927bdee32e49307ff) - columns year, pm25_mean;
    24 rows at verification.
  - SingStat Visits To Selected Places Of Interest, Annual
    (d_bea68c4536f907aa1915d237564bce37) - wide table: DataSeries plus one
    column per year; 34 rows at verification.
- 25 tools total (registry content only; no new endpoints).

## Verification

- IDs taken from official data.gov.sg dataset pages.
- One limit-1 datastore_search per new ID, paced 4s apart, inside the 3/10s
  client cap. Both returned success. No 429 observed or provoked.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in a single run,
  including the SingStat search check. One live run only.
- No dependencies, paid services, workflow files or secrets added.

## Findings and boundaries

1. Mailbox checked: no LTA correspondence (only newsletters and unrelated
   signup mail).
2. OneMap untouched per the 2026-11-24 parent decision.
3. Slack composer note (iteration 20): the channel URL can stick on the
   "Launching ash-lab" redirect; app.slack.com/client/T0CHUMMMG9K/C0CK5MDSKJ9
   loads reliably. When the composer ignores form fills, a synthetic paste
   event into the Quill editor plus a DOM click on the send button works.

## Not done / next

- NParks tabular candidates still pending a datastore-queryability check.
- SingStat monthly visits table, NEA ozone, remaining SingStat/MOH/PUB/MCCY
  tables are candidates.
- URA datasets wait on token rules.
