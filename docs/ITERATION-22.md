# Iteration 22: two more curated datasets (ozone, monthly visits to places of interest)

2026-12-09, checked around 08:31 Asia/Singapore.

## Delivered

- Registry extended 31 to 33 entries, each verified live once:
  - NEA Air Pollutant - Ozone (Maximum 8-hour Mean)
    (d_12e90ff1178704ebd56dc2fff04eef56) - columns year,
    ozone_maximum_8hour_mean; 26 rows at verification.
  - SingStat Visits To Selected Places Of Interest, Monthly
    (d_a1f42d77cc195898b7d4ea7359106189) - wide table: DataSeries plus one
    column per month (e.g. 1990Nov); 17 rows at verification.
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
3. Slack posting path from iteration 21 worked again: acquire with the
   app.slack.com/client URL, synthetic paste into the Quill editor, DOM
   click on the send button.

## Not done / next

- NParks tabular candidates still pending a datastore-queryability check.
- NEA carbon monoxide (d_fdf8b7d640136ddd3bf461abf33d9b40) and remaining
  SingStat/MOH/PUB/MCCY tables are candidates.
- URA datasets wait on token rules.
