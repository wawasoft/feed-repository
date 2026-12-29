# Second discovery sample

Source tooling: wawasoft/feedmine#7. Separate from pilot #5. This is a
screening experiment, with no production additions. The ID-only ledger
omits raw responses, titles, item texts, URLs and request headers.

| Origin | Draw | Parsed with items |
|---|---:|---:|
| Kagi | 1247 | 1095 |
| Fountain | 679 | 476 |
| China | 33 | 27 |
| Kagi + Fountain | 32 | 25 |
| Noticias | 8 | 4 |
| Kagi + China | 1 | 1 |
| Total | 2000 | 1628 |

81.4% returned parseable items. 199 responses were HTTP 403, 51 were
404, and 122 had other fetch or parsing issues. A failure is not an
editorial rejection. No paid generative model was used.

The local centroid classifier proposed 203 initial candidates. Its margin
is the difference of the top two cosine similarities, not confidence.
Sort initial candidates and all other records separately by SHA-256 of
audit-v1: followed by input_id. audit.csv records checks on the first
200 and 50 respectively. The review used titles, tags and selected item
headlines, not a blind full-text adjudication. Not-flagged is not approval.

At least 16 of 200 suggestions need topic changes, including software
architecture classified as building design, and .space domains classified
as astronomy. Another 15 are uncertain. Even the optimistic upper bound
of 184/200 misses the 190/200 gate. Retain all holds and block automatic
promotion. Further collection can continue independently. Subsequent
screening requires repeated topic evidence across distinct items.
