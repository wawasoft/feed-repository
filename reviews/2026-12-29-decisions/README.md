# Complete disposition of the 55,458 pending IDs

This review covers the frozen queue in #7 after subtracting its previews,
the multilingual supplement and fetch failures. The ledger contains exactly
one decision per input ID, checked by set equality with that queue.

| Decision | IDs |
|---|---:|
| Already staged in #8 | 1,459 |
| Additional preview here | 2,264 |
| Withheld for this edition | 51,735 |
| Total | 55,458 |

The 2,264 OPML records under preview/ are isolated drafts. The 1,459 from
the earlier pass are referenced only. The production snapshot is revision 14.
These review files do not update it.

## Evidence and checks

The offline reader checked 37,284 saved responses against a digest of feed
metadata and up to eight entries. A previous provider run returned HTTP 402
for 12,553 requests. Local screening handled those cases and another 4,162
with media or excerpt limitations. All 53,999 outstanding identities received
a decision. The cache and raw responses stay local.

Admission requires language agreement, alignment with the first topic
classifier and support from term counts or article votes. Conflicting
signals block staging. The classifier and the article votes share catalog
training material. They can share biases. The final checks include distinct
titles, excerpts, dates, redirects, policy and access signals, earlier
removals, host and title collisions. English descriptions came from 2,255
cached suggestions and nine locally extracted tag sets. Software and
computing accounts for 1,586 of the new drafts. The vocabulary and English
language gate favor that section.

## Files and spot checks

- ledger.csv contains the canonical input ID, outcome, first blocking reason,
  decision method, number of distinct items examined in the local reading,
  review route and original cohort. A keyword flag requires context. It is
  not a finding of misconduct or proof of a hard paywall.
- decisions.csv contains the staged IDs and proposed editorial fields.
- sample.csv records 200 initial proposals and 50 holds, ordered within
  each group by SHA-256 of the prefix frozen: or hold-v1: plus input ID.
  The desk check used short headlines, titles, and selected descriptions.
  Six mixed or ambiguous topics were held. One date and one tag set also
  failed the final rules. The 192 remaining entries are a spot check, not
  a measured approval rate. Held cases showed that useful material can
  need more context, especially for programming essays and mixed blogs.
- The policy and access route has 6,116 rows. Other holds concern topic
  evidence (29,389), language (7,700), more articles (5,803), possible
  identity or metadata conflicts (1,076), editorial copy (957) and media
  format (694). A hold keeps the source out of this edition. Reconsider
  when additional evidence resolves the recorded reason.

## Combined local build

Applying previews from #5, #7, #8 and this branch to the 76,181-source
review tree at 13b26e3 yielded 82,906 unique sources in 118 OPML files,
including 6,725 proposed additions. The compiler found zero invalid entries,
zero duplicate placements and zero failed files. SQLite quick_check passed
and full-text search contained 82,906 rows. This build measures structural
compatibility. The entries remain subject to editorial review and the
scheduled availability checks before release.
