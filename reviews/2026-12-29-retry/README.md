# First delayed feed recheck

The first crawl covered 72,569 non-pilot addresses plus 69 pilot quarantine
rechecks. Of those 72,638 original attempts, **2,727** met the collector's
transient error and timing rules. Each was retried once. All original
attempts remain intact in the local history. No other queue row was retried.

- 597 (21.9%) returned a parseable feed with items.
- 2,130 remained unresolved. This is not an editorial rejection.
- The responses with items contained 10,279 sampled entries across
  595 distinct canonical destination IDs. Neither number
  measures novelty against the catalog.

Attempts started between 2026-12-30 00:34:13 UTC and 2026-12-30 00:36:26 UTC.
Eligibility required an initial transient error, at least six hours since
the previous attempt, and expiry of any longer Retry-After delay. The
collector excludes permanent errors and prior successes. The next pass
requires at least 48 hours since this retry.

## By original error

| Group | Retried | With items | Still unresolved |
|---|---:|---:|---:|
| 429 | 1,649 | 486 | 1,163 |
| 500 | 83 | 12 | 71 |
| 502 | 29 | 4 | 25 |
| 503 | 63 | 3 | 60 |
| 504 | 4 | 2 | 2 |
| ClientConnectorDNSError | 689 | 18 | 671 |
| ClientConnectorError | 39 | 1 | 38 |
| ServerDisconnectedError | 8 | 0 | 8 |
| TimeoutError | 163 | 71 | 92 |

## By original cohort

The retry group is the pilot quarantine. Second denotes the 2,000-source
sample. The remaining groups are the eight expansion waves.

| Group | Retried | With items | Still unresolved |
|---|---:|---:|---:|
| retry | 16 | 0 | 16 |
| second | 30 | 5 | 25 |
| wave1 | 115 | 29 | 86 |
| wave2 | 406 | 189 | 217 |
| wave3 | 405 | 86 | 319 |
| wave4 | 348 | 53 | 295 |
| wave5 | 363 | 56 | 307 |
| wave6 | 372 | 58 | 314 |
| wave7 | 397 | 58 | 339 |
| wave8 | 275 | 63 | 212 |

## Errors after recheck

| Result | Count |
|---|---:|
| 429 | 1,127 |
| ClientConnectorDNSError | 658 |
| TimeoutError | 82 |
| 500 | 69 |
| 503 | 57 |
| ClientConnectorError | 35 |
| 502 | 25 |
| 404 | 21 |
| ParseError | 12 |
| 403 | 10 |
| oversize | 9 |
| ServerDisconnectedError | 7 |
| ConnectionTimeoutError | 5 |
| empty | 5 |
| 504 | 2 |
| ClientConnectorCertificateError | 2 |
| 523 | 1 |
| not-feed | 1 |
| 401 | 1 |
| 400 | 1 |

These are availability results only. Recovered feeds still require identity,
editorial, access and policy checks. No article bodies, source URLs or raw
responses are published. See #5, #6, #7 and wawasoft/feedmine#7.
