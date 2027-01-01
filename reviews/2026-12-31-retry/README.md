# Second delayed availability check

Of the 2,130 cases unresolved in #9, **2,062** qualified for another
attempt. **330** of these returned feeds with entries. Across
both passes, 927 of the original 2,727 addresses returned
items. 68 were ineligible this time and 1,732
still failed, leaving 1,800 unresolved in the original cohort.

Five additional addresses had previously returned HTTP 503 with a 24-hour
Retry-After. Their first delayed attempt was deferred beyond #9. All five
had waited over 48 hours by this check and one returned items.

In total, **331 of 2,067 attempts (16.0%)** returned
feeds with items and 1,736 remained unresolved. The successful
responses contained 6,184 sampled entries across 331 distinct
canonical destinations. They still require duplicate and editorial checks.

## Audit

The audit recorded rowid 75,365 before starting and appended rows
75,366 through 77,432. Every new row was matched to the immediately
preceding attempt for its ID. The original history remains in the local
database. All eligible IDs were retried exactly once. Attempt starts ranged
from 2027-01-01 01:39:06 UTC to 2027-01-01 01:44:14 UTC. The shortest delay was
49.08 hours. Each attempt respected Retry-After.

## By error on the preceding attempt

| Group | Attempts | Returned items | Unresolved |
|---|---:|---:|---:|
| 429 | 1,127 | 291 | 836 |
| 500 | 69 | 5 | 64 |
| 502 | 25 | 3 | 22 |
| 503 | 62 | 7 | 55 |
| 504 | 2 | 0 | 2 |
| ClientConnectorDNSError | 658 | 7 | 651 |
| ClientConnectorError | 35 | 0 | 35 |
| ServerDisconnectedError | 7 | 0 | 7 |
| TimeoutError | 82 | 18 | 64 |

## By cohort

The retry cohort covers the pilot quarantine. The second cohort is the
2,000-source sample. Waves 1–8 cover the subsequent expansion batches.

| Group | Attempts | Returned items | Unresolved |
|---|---:|---:|---:|
| retry | 16 | 0 | 16 |
| second | 25 | 1 | 24 |
| wave1 | 83 | 7 | 76 |
| wave2 | 205 | 42 | 163 |
| wave3 | 309 | 42 | 267 |
| wave4 | 290 | 41 | 249 |
| wave5 | 302 | 57 | 245 |
| wave6 | 303 | 48 | 255 |
| wave7 | 330 | 45 | 285 |
| wave8 | 204 | 48 | 156 |

## Unresolved results on the new attempt

| Result | Count |
|---|---:|
| ClientConnectorDNSError | 643 |
| ConnectionTimeoutError | 533 |
| 429 | 280 |
| 500 | 62 |
| TimeoutError | 57 |
| 503 | 55 |
| ClientConnectorError | 33 |
| 404 | 25 |
| 502 | 21 |
| oversize | 9 |
| ServerDisconnectedError | 7 |
| 400 | 3 |
| ParseError | 2 |
| 504 | 2 |
| not-feed | 2 |
| empty | 2 |
