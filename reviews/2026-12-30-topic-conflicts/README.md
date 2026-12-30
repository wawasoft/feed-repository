# Article evidence for 45,067 English-screened sources

This branch completes the cohort from #10 alongside #11. It stages 296
additional drafts and holds 44,771. Among the original 12,531 direct topic
conflicts, 210 are staged and 12,321 remain withheld. The two outcome files
in #11 and this PR have disjoint ID sets. Their union matches all 51,735 holds.

| Cohort | Input | Preview | Held |
|---|---:|---:|---:|
| Multilingual and unknown (#11) | 6,668 | 104 | 6,564 |
| Previously labeled English (here) | 45,067 | 296 | 44,771 |
| Unique inputs | 51,735 | 400 | 51,335 |

## How to read the files

outcomes.csv records both topic suggestions, recurrence across separate
articles, evidence in headlines, the prior reason and the first blocking
reason this time. The outcome column distinguishes holds from the OPML
preview. Earlier gates include unresolved publisher or identity evidence,
media format, commercial activity, access concerns and previous editorial
holds. Keyword flags require context. A hold is a decision for this edition.

The local Swift tool used Apple's Natural Language framework to compare
alternating sets of items. Both halves had to return the same language at
a minimum confidence of 0.80. In this cohort 39,968 agreed, 5,048 were
inconclusive and 51 conflicted. Combining both PRs gives 44,990 agreements,
5,662 inconclusive results, 195 conflicts and 888 unresolved starting codes.
The local sentence vectors were tested as diagnostics in six languages.
Their rankings varied too much across languages to use as a release test.

## Topic and access review

Each proposal needed five distinct posts, evidence in multiple headlines,
three recurring concepts, dates, sufficient excerpts, a consistent feed
identity and agreement across language checks. Prior catalog history and the
other staged batches were checked before drafting. Competing topics and
conflicting article votes block selection. Of the 296 entries, 181 have
support from an earlier classifier. The other 115 met the higher recurrence
threshold. Software accounts for 268. These rules favor publications with
a specialized vocabulary and can miss good general-interest material.

The initial English screen produced 384 candidates. sample.csv uses the
first 100 sorted by SHA-256 of native: followed by the canonical input ID.
The spot check examined titles and editorial terms, with additional headline
checks on borderline cases. Protected entries, generic site names,
commercial signals and mixed coverage prompted additional checks across
the cohort. We withheld 23 sampled entries and 88 in total, including 74
prior topic conflicts. The sample informed the gates and cannot be used
as an independent estimate of precision. The descriptions are local drafts
generated from repeated concepts. The checks cover article excerpts, not
the full text or every article’s access terms.

## Integration rehearsal

The isolated English OPML compiled to 296 unique placements. The merged
local tree at review 13b26e3 plus the previews from #5, #7, #8, #10,
#11 and this branch produced 83,306 unique source IDs, 83,306 placements
and 83,306 search rows in 118 files. The compiler reported no invalid
sources, duplicate placements or failed files. SQLite integrity_check
returned ok. The 6,668 rows in #11 are counted only once.

Production still uses its signed manifest. Only reviews/ is changed here.
