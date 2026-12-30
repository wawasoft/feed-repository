# Multilingual editorial review

This is the non-English and undetermined portion of the 51,735 IDs withheld
in #10. We used the original public RSS/Atom survey and the locally stored
second reading. This round used no remote inference or fresh downloads.

Of 6,668 records, 104 enter the isolated OPML preview and 6,564 remain held.
The preview includes 26 Japanese, 16 Chinese, 16 Spanish, 15 French, 14 German,
11 Portuguese, 3 Italian and one each in Dutch, Romanian and Turkish.

## Language and recurring subjects

The first two language checks use py3langid and CLD2. We also ran Apple's
NLLanguageRecognizer in Swift on alternating posts. Each half had to agree
at 0.80 confidence or above. Of the 6,668, the Apple check agreed with the
recorded language in 5,022 cases, was inconclusive in 614, and differed in
144. In 888 cases the starting language was unknown. No disputed or unknown
language was promoted. Language alone gives no geographic assignment.

The topic pass checks distinct article links, counting each concept once
per item. At least five items, half the sample and three headlines must
support a theme. Three separate terms must recur at least twice. A competing
section with more than half the winning count blocks the decision. A stronger
threshold applies when earlier classifiers supply no supporting vote.
The Portuguese editorial pass also tested fifteen preselected publications
against dedicated terms from their archived headlines and excerpts. Eleven
passed the recurrence test and seven made the preview after other gates.
One of those withheld was Brazilian Space, flagged as a possible alias.
All eleven Portuguese proposals have edited English metadata.

OPML descriptions and tags are drafts in the catalog's editorial language.
43 have individual copy and 61 use local topic templates. The native Apple
sentence embeddings had uneven topic rankings across languages. We recorded
those diagnostics locally and excluded them from the acceptance criteria.
The lexical screens do not prove long-term availability or full article access.

## Reconciliation

Each row of outcomes.csv links back to #10 by input_id. The two evidence
counts apply to the winning section. A blank topic means the row was held
before a topic passed. The decisions file contains only the 104 staged IDs.
The catalog compiler reported 104 unique sources and placements, zero
duplicate placements and 104 search rows. SQLite quick_check returned ok.
Only the reviews directory changes in this PR.
