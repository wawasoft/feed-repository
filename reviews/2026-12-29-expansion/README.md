# Expansion review · 29 December 2026

This is an isolated review snapshot. It does not replace Feeds/ or the
signed manifest. Includes the 2,000 rows from #6 exactly once. Combine
with the 1,000 pilot IDs in #5 for the original 73,569. Tooling lives in
wawasoft/feedmine#7. Base for exclusions and training is local catalog
review 13b26e3, including the 944 removals. Reconcile before release.

| Cohort | Attempts | Feeds with items | OPML proposals |
|---|---:|---:|---:|
| second | 2,000 | 1,628 | 56 |
| wave1 | 5,000 | 4,056 | 155 |
| wave2 | 10,000 | 7,898 | 285 |
| wave3 | 10,000 | 7,956 | 279 |
| wave4 | 10,000 | 7,848 | 268 |
| wave5 | 10,000 | 7,939 | 256 |
| wave6 | 10,000 | 7,899 | 291 |
| wave7 | 10,000 | 7,930 | 320 |
| wave8 | 5,569 | 4,393 | 143 |
| Total | 72,569 | 57,547 | 2,053 |

These are initial results. The raw database and article excerpts stay local.
The CSV fields identify input and final URLs by canonical SHA-256, the
origin stratum, initial flags, resulting decision, inferred language and
any topic supported by repeated terms. Proposed subcategory is evidence,
not a final decision. Matching items count distinct text samples, not views.

- fetch (15,022) includes blocks, errors, empty feeds and parse failures.
- hold (14,922) includes language and translation work, policy,
  redirects, non-text media, sparse items or shared article links.
- insufficient (39,574) lacks repeated evidence or distinct terms.
- disagree (778) means the two classifiers differ.
- Other holds include prior host/title matches, access concerns, missing
  dates and invalid or ambiguous metadata. All are reviewable.
- preview (2,053) is a conservative proposal. Only English text
  progressed in this automated pass. See the manual supplement below. No geographic assignments inferred from language.
  The narrow vocabulary favors technology and several recurring genres.
  Tags and templated English descriptions need editorial review. A parsed
  feed does not prove free article access, originality or long-term availability.

Calibration sampled 200 provisional rows from waves 1–4 before final
access checks, ordered by SHA-256 of recheck: followed by the original ID.
The review compared topic groups with titles and selected item headlines.
calibration.csv marks cases needing particular attention. Blank means no
flag during that limited check. No blind precision claim or release approval
is implied. Examples included free textbook downloads and book promotion,
leading to additional holds. The final cross-wave pass also checks duplicate
IDs and shared item URLs. No generative model API was called.

Input archive digests (SHA-256)

- FeedMine-Expansao.zip `2166ae51d25d1cd1317aa33c2136c15f289a3a67a9a36654e9c1ccfc9a860304`
- FeedMine-Curadoria.zip `020103a6f849474dade88581ee64dc32998911dc1e45761424e1cb14b3c51b8e`

Local combined build on the isolated review tree counted 76,181 prior
sources, 913 pilot entries and 2,053 new proposals. The compiler and FTS
both counted 79,147 entries with zero duplicates or invalid sources,
118 files and SQLite quick_check ok. Both audits' explicit holds are
excluded. This is a structural dry run, not the live catalog.

## Multilingual supplement

The CSVs above preserve the automatic decisions. multilingual/decisions.csv
supersedes the hold decision for exactly 36 IDs. These are a subset of the
same 72,569 inputs, not new attempts. An editorial pass compared publication
titles and article headlines against repeated topic signals in Portuguese,
Spanish and Chinese. Of 41 selected for English descriptions and tags, four
remained possible aliases and one lacked sufficient distinct terms.
The separate OPML supplement contains 8 Portuguese, 16 Spanish and 12
Chinese sources. This is a targeted review, not a random sample.

Together the two previews in this PR contain 2,089 entries. With #5 there
are 3,002 proposed additions to the 76,181-source review tree. The public
manifest is unchanged. The remaining 55,458 parseable sources still need
evidence or review. No unchecked source is approved by this report.

The final combined dry run produced 79,183 sources, placements and search
rows, zero duplicates and zero invalid sources across 118 files.
