# Deep review · 29 December 2026

Isolated review snapshot. Does not replace `Feeds/` or the signed manifest.
Built on top of `reviews/2026-12-29-expansion` (2,053 proposals + 36 manual
multilingual decisions) and the local evidence in `feedmine-expansion`.
All processing was local. No generative model API was called.

## What was reviewed

The 55,458 feeds that the first pass left pending (`hold`, `insufficient`,
`disagree`, other holds) after subtracting the 36 hand-reviewed multilingual
decisions. Their existing collection was reused; where at least three item
summaries had hit the 400-character cutoff (23,598 feeds) the feeds were
fetched again to keep up to 1,600 characters per item (23,514 completed,
84 failed and kept the earlier sample).

Two independent local topic detectors were required to agree before any
draft was written:

- a per-item LinearSVC (trained on 52,562 catalog items; 5,087/5,699 on a
  held-out split, which alone is not an approval signal) voting across
  distinct items, and
- the multilingual term automaton over article titles and summaries.

The verdict also had to match the first-pass centroid, stay inside the plain
`topic`/`candidate` screen states with text media, have no policy, paywall or
promotion flag, and be English. Language was re-measured locally with cld2
from up to 500 characters of several items.

| Stage | Feeds |
|---|---:|
| Pending after manual multilingual review | 55,458 |
| Per-item classifier and term automaton agree | 2,702 |
| Plain screen state, text media | 2,345 |
| No policy, access or promotion flag | 2,056 |
| English (both first pass and cld2) | 2,047 |
| Matches first-pass centroid | 1,677 |
| **New OPML proposals** | **1,459** |

The remaining 218 hold for metadata (115), possible alias (74), missing date
(12), access review (10), policy (5) and prior history (2). 53,781 feeds stay
pending without sufficient repeated evidence.

## Files

- `decisions.csv` — one row per proposal: input ID, final ID, language,
  subcategory, tags and draft description.
- `preview/` — 15 OPML files with the proposed placements.
- `audit.json` — 120 proposals in deterministic order
  (`sha256("deep:" + input_id)`) for editorial spot checks.
- `summary.json` — outcome counts of the combining pass.

## Reading the result

- 1,055 of the 1,459 proposals are Software & Computing; the vocabulary is
  narrow and favors technology, so the share is not an estimate for the queue.
- Descriptions are short drafts generated from the observed tags, not
  editorial prose. Tags are provisional words present in the items. Both need
  editorial review.
- No geographic assignment was inferred from language. No ownership,
  originality or free article access is claimed; a parsed feed proves none.
- A feed that passed is not guaranteed to stay online. The 14-day stability
  recheck still applies before release.

## Structural dry run

Compiling the three proposal previews together (`2026-12-29-expansion`
preview + multilingual preview + this preview) with the app's
`build_catalog.py`: 3,548 sources, 50 nodes, 3,548 placements, 0 duplicate
placements, FTS count 3,548, `pragma quick_check` ok. Identity, host and
title checks found no overlap with the app catalog, local review 13b26e3,
the first-pass proposals or the 36 manual decisions.

## Input archive digests (SHA-256)

- FeedMine-Expansao.zip `2166ae51d25d1cd1317aa33c2136c15f289a3a67a9a36654e9c1ccfc9a860304`
- FeedMine-Curadoria.zip `020103a6f849474dade88581ee64dc32998911dc1e45761424e1cb14b3c51b8e`
