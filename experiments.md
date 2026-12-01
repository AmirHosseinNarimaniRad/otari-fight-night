# Experiments

All fights at `PRESET=medium ROWS=50` unless noted, on an Apple M4 Pro with 24 GB, Ollama 0.40.19, Otari 0.54.0.
Net repair is in %. Every run's card had an integrity check: 100% local, answer-key clean, stock `13571dac3037`,
referee `c90c3df` unmodified, `qwen2.5:3b` digest `357c53fb659c`. The noise is large: the stock team scored 46.2% and
42.5% on the same seed, so a single run proves little. Configs are compared on the same 3 seeds:
20261120, 1001 and 2002.

## E0: Baseline (starter `team.yml`: clean + check, qwen2.5:3b, batch 5, `prompts/clean.md`)

| seed | stock | starter | fixed / broken | lost rows |
|---|---|---|---|---|
| 20261120 | 39.8 | 45.5 | 55 / 15 | 20 |
| 1001 | 46.2 | 35.0 | 44 / 16 | 9 |
| 2002 | 60.4 | 62.5 | 64 / 4 | 6 |
| **mean** | | **47.7** | 163 / 35 | |

Diagnosis (cell by cell, seed 20261120):
- Most misses are cells the model never touched: vendor 13, category 10.
- Some rows are lost: a few requests return 0–1 of 5 rows.
- Values bleed between rows (one row's vendor ends up on another).
- The prompt lists only 4 category synonyms.

## E1: Clean prompt with generator-level knowledge. KEPT

- **Hypothesis:** the full canonical vendor list, the vendor→category map, all category synonyms, explicit date and amount rules, and the note vocabulary (all from `fightnight/corrupt.py`, allowed by AGENTS.md) let a 3B model fix vendor and category, the weakest columns.
- **Change:** new `prompts/clean-kb.md`; the `clean` stage uses it. Nothing else changed. Near-miss vendors are handled by a general rule ("closest canonical name"), not by examples from any data file.
- **Result:**

| seed | stock | E1 | fixed / broken | lost rows |
|---|---|---|---|---|
| 20261120 | 39.8 | 40.9 | 51 / 15 | 18 |
| 1001 | 42.5 | 46.2 | 55 / 18 | 13 |
| 2002 | 61.5 | 62.5 | 69 / 9 | 15 |
| **mean** | | **49.9** (+2.2 vs E0) | 175 / 42 (+12 fixed, +7 broken) | |

- Category and note repair rise on every seed. Vendor rises slightly.
- Broken cells come mostly from junk rows kept: a junk row the model leaves out of its reply stays in the file, and costs 5 cells.
- The ROWS=20 screen said -8.4, mainly from 2 junk rows. ROWS=20 is too noisy to judge.
- **Decision:** kept, a small but consistent gain in cells fixed. The next lever is returning every row (batch size).

Seed 3003 added later as a tiebreak: E1 scored 59.3 (62 fixed / 8 broken). **E1 mean over 4 seeds: 52.2**
(237 fixed / 50 broken).

## E2: Batch-size sweep on the clean stage (check stays at batch 5)

- **Hypothesis:** smaller batches lose fewer rows (and so keep fewer junk rows); bigger batches cost fewer requests.
- **Change:** the `clean` stage's `batch` only: 3 and 8, against E1's 5.

| seed | E1 batch 5 | E2a batch 3 | E2b batch 8 |
|---|---|---|---|
| 20261120 | 40.9 (51/15) | 54.5 (58/10)* | 34.1 (41/11) |
| 1001 | 46.2 (55/18) | 50.0 (47/7) | 47.5 (44/6) |
| 2002 | 62.5 (69/9) | 51.0 (67/18) | not run |
| 3003 | 59.3 (62/8) | 51.6 (62/15) | not run |
| **mean** | **52.2** | **51.8** | 40.8 (2 seeds) |
| requests per run | 24–26 | 32–34 | 20–21 |

(fixed/broken in brackets.) \* One check-stage request failed in this run: Ollama returned HTTP 500, which Otari passed on as 502.
It was transient, and those rows were kept as they were.

- Batch 8 fixed the fewest cells and lost the most rows (21 on seed 20261120) with no time saving, so it was stopped after 2 seeds.
- Batch 3 is steadier across seeds, with better vendor repair and worse date repair. Its mean and totals match batch 5, but it needs about 30% more requests for the same seconds.
- **Decision:** keep batch 5. Batches 3 and 8 are reverted.

## E3: The check stage (all 4 seeds; baseline = committed d9ce154 = E1 at batch 5)

| config | 20261120 | 1001 | 2002 | 3003 | **mean** | spread | fixed / broken | mean Δ vs stock (same run) | team secs (mean) | requests |
|---|---|---|---|---|---|---|---|---|---|---|
| d9ce154 (E1): clean-kb + check.md | 40.9 | 46.2 | 62.5 | 59.3 | **52.2** | 21.6 | 237 / 50 | +6.7 | 96.8 | 24–26 |
| E3a: no check stage | -3.4 | 1.2 | 0.0 | 11.0 | **2.2** | 14.4 | 122 / 114 | -46.3 | 43.4 | 12–13 |
| E3b: check-formats.md | 50.0 | 50.0 | 68.8 | 57.1 | **56.5** | 18.8 | 247 / 45 | +2.8 | 94.6 | 24–26 |
| E3c-ii: route id → junk + E3b | 60.2 | 70.0 | 69.8 | 57.1 | **64.3** | 12.9 | 250 / 22 | +16.6 | 96.4 | 25 |

The stock team's own score on one seed varied a lot across these runs (seed 20261120: 33.0–54.5), so the mean
Δ vs stock is noisier than the team's absolute score on the same seed.

### E3a: Ablation, check stage removed. REVERTED
- **Hypothesis:** check costs about 54% of request time; maybe it isn't needed.
- **Result:** collapse to a mean of 2.2. Without check, 6–10 duplicate ids and 3–6 junk rows stay in the output, and a duplicated id scores none of its repairs.
- **Mechanism (from the cards):**
  - With check, the team side shows 30–41 "real rows a model tried to delete (refused)". Without it, 0–1.
  - The check model marks most rows `drop: true`. The referee honors only drops of empty-id junk and of extra copies of a duplicated id (pipeline.py:207-231).
  - So the check stage's value is mostly deduplication through over-dropping. Clean alone almost never drops.
- **Decision:** check stays.

### E3b: Format-only check prompt. KEPT
- **Hypothesis:** a check that fixes only wrongly formatted cells (canonical vendor list, the 8 categories, date/amount/note formats), leaves correct cells alone, and keeps the junk and duplicate drop wording will break fewer clean cells without losing deduplication.
- **Change:** new `prompts/check-formats.md`; the check stage uses it. Nothing else changed.
- **Result:**
  - Mean 56.5 vs 52.2 (+4.3), better on 3 of 4 seeds.
  - +10 fixed, -5 broken.
  - Deduplication intact: 0 duplicates kept, 30–39 refused drops.
- **Decision:** kept.

### E3c-ii: Code route on empty id → one-request junk stage (qwen2.5:3b, no new model). KEPT
- **Hypothesis:** junk rows kept (2/1/1/0 in E3b, 5 broken cells each) can be removed reliably if code separates empty-id rows and a tiny map stage marks them `drop: true`. Junk also stops taking up the clean stage's batch slots.
- **Generator facts:**
  - corrupt.py:98, 127-140: junk rows always have id `""`. There are four shapes: a header repeat, TOTAL, all-empty, all-dashes. At least one per file.
  - Exact and near-duplicates keep their source row's id (corrupt.py:121-126), so they are *not* junk, and the route doesn't touch them.
- **Verified offline** with the real `load_team` and `run_team` and a fake model: `to: {"": junk}` catches empty and whitespace-only ids. Rows with an id pass the route untouched to the next stage.
- **Change:** `split` (route by id) + `junk` (map, batch 10, `prompts/junk.md`) placed before clean. The E3b stages are unchanged.
- **Result:**
  - Mean **64.3** (+12.1 vs d9ce154, +7.8 vs E3b). Best on 3 of 4 seeds; ties E3b on 3003.
  - Spread narrowed to 12.9. Broken cells halved (22 vs 45).
  - **Junk kept 0 on all 4 seeds.**
  - Stage table: the junk stage made 1 request per fight on 3–6 rows, took 1.9–2.8 s, and lost 0 rows. Clean and check each dropped to 12 requests.
  - Total time is unchanged (96 s). Duplicates slipped twice (dup kept 2 on 2002, 1 on 3003) because check's over-dropping varies.
- **Decision:** kept. Rules note: a model makes the drop decision; code only routes by id, using a generator fact that AGENTS.md allows. This has been raised with the organizers.

## E4: Deduplication reliability (all 4 seeds; baseline = committed 8ea9653 = E3c-ii, check batch 5)

| config | 20261120 | 1001 | 2002 | 3003 | **mean** | spread | fixed / broken | dup kept (sum) | team secs (mean) | requests | max check tokens/request |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 8ea9653: check batch 5 | 60.2 | 70.0 | 69.8 | 57.1 | **64.3** | 12.9 | 250 / 22 | 3 | 96.4 | 25 | ~1,660 |
| E4a: check batch 10 | 51.1 | 56.2 | 65.6 | 57.1 | **57.5** | 14.5 | 233 / 28 | 0 | 93.5 | 19 | 2,275 |
| E4a: check batch 15 | 64.8 | 65.0 | 61.5 | 49.5 | **60.2** | 15.5 | 241 / 28 | 0 | 101.7 | 17 | 3,158 (77% of the 4,096 context) |
| E4b: clearer duplicate rule, batch 5 | 59.1 | 58.8 | 75.0 | 61.5 | **63.6** | 16.2 | 252 / 25 | 4 | 95.6 | 25 | ~1,670 |

- **E4a. Hypothesis:** bigger check batches put more copies of a transaction into the same request, so fewer duplicates are kept. **Change:** check `batch` only, to 10 and then 15; prompt unchanged.
  - **Result:** duplicates kept fell to 0 at both sizes, but date repair fell (batch 10: 58–79%; batch 15: 50–84%, against 62–90%) and fewer cells were fixed.
  - Batch 15 also gets close to the context limit and adds time. Net is negative.
  - **Decision:** reverted to batch 5.
- **E4b. Hypothesis:** an explicit, general duplicate rule ("rows that share an id are copies even if a copy differs by a typo, case or spacing; keep the first, drop later copies") improves deduplication at batch 5.
  - **Result:** no change (4 duplicates kept vs 3; mean 63.6 vs 64.3, within noise).
  - The copies are shuffled into different batches, so at batch 5 the checker rarely sees both. Wording can't fix what isn't in the request.
  - **Decision:** reverted.
- Takeaway: deduplication depends on batch composition, and the fix that works (bigger batches) costs repair quality. Batch 5 stays the best trade-off. No new use of the referee's drop-refusal behavior was introduced.

## E5: Pound for pound, every stage on qwen2.5:1.5b. REVERTED
- **Pre-check:** official public tag `library/qwen2.5:1.5b`, standard layers only, 0.99 GB, digest `65ec06548149`. Pulled explicitly to `_store/ollama-models`.
- **Hypothesis:** half the weights (0.99 vs 1.93 GB) and a faster model could raise net repair per GB if quality holds.
- **Change:** `model:` on junk, clean and check changed from qwen2.5:3b to qwen2.5:1.5b. Nothing else changed.

| seed | stock | E5 | fixed / broken | dup / junk kept | team secs | repair per GB (team / stock) |
|---|---|---|---|---|---|---|
| 20261120 | 44.3 | 8.0 | 41 / 34 | 7 / 6 | 67.6 | 8.1 / 23.0 |
| 1001 | 43.8 | 1.2 | 32 / 31 | 6 / 4 | 62.8 | 1.2 / 22.7 |

- **Mechanism:** the 1.5b model never sets `drop` (0 refused drops in both runs, against 26–44 for 3b), even in the junk stage, whose only task is adding `"drop": true`. So all junk and duplicates stay. It is about 30% faster, but that doesn't come close to compensating.
- **Decision:** failed "beats stock on every seed" on both seeds tried, so it was stopped after 2 seeds and reverted. The 1.5b model is still installed (0.99 GB); removing it is the user's decision.

## Final robustness check: committed config 8ea9653 (team sha `302b245c0481`), seeds not used in tuning

Stock ran in the same fight each time. Every card was clean: 100% local, answer-key clean, stock `13571dac3037`,
referee `c90c3df`, digest `357c53fb659c`.

| seed | stock | team | Δ | fixed / broken | dup / junk kept | team secs | requests | repair per GB (team / stock) |
|---|---|---|---|---|---|---|---|---|
| 4242 | 49.5 | 57.0 | +7.5 | 62 / 9 | 1 / 0 | 86.5 | 23 | 29.5 / 25.6 |
| 5150 | 67.5 | 58.4 | **-9.1** | 51 / 6 | 0 / 0 | 87.9 | 23 | 30.3 / 35.0 |
| 6006 | 59.6 | 62.8 | +3.2 | 62 / 3 | 2 / 0 | 92.6 | 25 | 32.5 / 30.9 |
| 7777 | 68.6 | 61.9 | **-6.7** | 77 / 12 | 1 / 1 | 98.5 | 27 | 32.1 / 35.5 |
| **mean** | 61.3 | **60.0** | **-1.3** | | | 91.4 | | |
| spread | 19.1 | **5.8** | 16.6 | | | | | |

Repeats on seed 4242 (same file 3 times):
- team 57.0 / 52.7 / 55.9 (spread 4.3)
- stock 49.5 / 40.9 / 48.4 (spread 8.6)
- Δ +7.5 / +11.8 / +7.5

**Reading:**
- The team's own score is steady: 52.7–62.8 across 4 fresh seeds and repeats, about 60 on average, close to its 64.3 on the tuning seeds.
- Stock swings 41–69 on its own, and on 2 of 4 fresh seeds it scored higher than usual (67.5 and 68.6).
- The +16.6 mean Δ on the tuning seeds was partly a selection effect (the config was chosen on those seeds) and partly favorable stock noise.
- Across all 8 seeds, with the first run of each: Δ mean +7.7, wins 6 of 8.
- **Remaining weaknesses:**
  - vendor repair (30–58%)
  - cells broken by the checker (up to 12)
  - one junk-stage glitch: on seed 7777 the model wrote the text `drop:true` into every cell of a header-like junk row instead of adding a `drop` key, so 1 junk row was kept (5 broken cells)

## E6: Junk key, specialist clean stages (4 tuning seeds; baseline = 8ea9653)

| config | 20261120 | 1001 | 2002 | 3003 | **mean** | spread | fixed / broken | rows lost (sum) | team secs (mean) | requests | repair per GB | mean Δ vs stock |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8ea9653 | 60.2 | 70.0 | 69.8 | 57.1 | **64.3** | 12.9 | 250 / 22 | 47 | 96.3 | 25 | 33.3 | +16.6 |
| E6a: explicit junk key | 61.4 | 67.5 | 68.8 | 58.2 | **64.0** | 10.6 | 249 / 22 | 39 | 91.3 | 25 | 33.1 | +13.8 |
| E6b: E6a + clean split into 2 specialists | 71.6 | 73.8 | 76.0 | 79.1 | **75.1** | 7.5 | 279 / 12 | 9 | 137.7 | 35–37 | 38.9 | +29.1 |

Per-column repair, mean of 4 seeds (%):

| config | date | vendor | amount | category | note |
|---|---|---|---|---|---|
| 8ea9653 | 76.5 | 46.3 | 94.4 | 68.6 | 67.3 |
| E6a | 74.6 | 48.5 | 92.6 | 68.4 | 67.3 |
| E6b | **85.8** | **52.0** | 93.3 | **80.5** | **85.0** |

### E6a: Junk prompt spells out the exact key. KEPT (robustness)
- **Hypothesis:** on fresh seed 7777, the junk stage wrote the text `drop:true` into every cell of a header-like row instead of adding a key, so a junk row was kept. Spelling out the key ("add the key "drop" with the JSON value true; change no other cell; keep all six keys; never write drop inside a cell") prevents that.
- **Change:** `prompts/junk.md` only.
- **Result:**
  - Neutral on the tuning seeds: 64.0 vs 64.3, the same fixed/broken totals, and junk kept 0 on all 4 (the baseline was also 0 there).
  - Targeted rerun on seed 7777: junk kept 0 (the baseline kept 1), 68.6 vs 61.9 for the baseline. That's one run of a random failure.
- **Decision:** kept as a free robustness fix, not a measured score gain.

### E6b: Clean split into two specialist map stages on qwen2.5:3b. KEPT (pending fresh-seed confirmation)
- **Hypothesis:** a 3B model does better with a narrow job. Stage A fixes vendor and category (canonical vendor list, vendor→category map, synonyms, plus the amount/category swap because it involves category). Stage B fixes date, amount and note. Each leaves the other columns exactly as given.
- **Change:**
  - The `clean` stage is replaced by `clean-vc` (`prompts/clean-vendor-category.md`) and `clean-dan` (`prompts/clean-date-amount-note.md`), both batch 5, qwen2.5:3b. Same generator-level knowledge, nothing from `data/`.
  - Confound: the specialist prompts drop the `{sample}` reference rows, which halves the tokens per request (max about 1,100 vs about 2,070).
- **Result:**
  - Mean **75.1** (+11.1 vs 8ea9653). Better on every seed (+11.4, +3.8, +6.2, +22.0).
  - The spread narrowed to 7.5, broken cells nearly halved (12 vs 22), and lost rows fell from 47 to 9.
  - Date, category and note repair all rose by about 10–18 points.
  - Weights are unchanged at 1.93 GB. Repair per GB went from 33.3 to 38.9.
  - **Cost:** +43% team time (137.7 vs 96.3 s) and 35–37 requests instead of 25.
- **Observed:** the specialists also set `drop` on some rows. The referee's `map` stage appends 'A junk row or a duplicate that should be removed gets "drop": true' to every request (pipeline.py:241). The clean-vc stage passed fewer rows to the next stage (for example 57 → 52 on seed 2002) and refused drops reached 60.
  - Our prompts never ask for drops. This is the harness's own instruction plus the existing referee behavior. It's the same mechanism as in E3a, not a new use.
- **Decision:** kept, pending confirmation on 4 new seeds.

### E6b confirmation on 4 new seeds (never used before)

| seed | stock | E6b | Δ | fixed / broken | rows lost | dup / junk kept | team secs | requests |
|---|---|---|---|---|---|---|---|---|
| 8181 | 57.1 | 73.6 | +16.5 | 73 / 6 | 0 | 0 / 0 | 133.2 | 37 |
| 9090 | 45.6 | 73.4 | +27.8 | 65 / 7 | 1 | 0 / 0 | 137.5 | 37 |
| 1234 | 65.4 | 73.1 | +7.7 | 64 / 7 | 0 | 0 / 0 | 131.5 | 34 |
| 5678 | 49.5 | 78.5 | +29.0 | 79 / 6 | 0 | 0 / 0 | 124.9 | 34 |
| **mean** | 54.4 | **74.7** | **+20.3** | | | | 131.8 | |
| spread | 19.8 | **5.4** | 21.3 | | | | | |

- Every card was clean.
- E6b beat stock on all 4 new seeds. Its own score (74.7, spread 5.4) matches the tuning seeds (75.1), so no sign of overfitting.
- Compare the earlier fresh-seed check of 8ea9653: 60.0 mean, Δ -1.3, 2 of 4 wins.
- **Decision:** E6b confirmed as the current best.

## E7: Ablation and further splitting (tuning seeds; baseline = 8f3119f = E6b)

| config | 20261120 | 1001 | fixed / broken | dup / junk kept | team secs | requests | per-column (date / vendor / amount / category / note) |
|---|---|---|---|---|---|---|---|
| 8f3119f (E6b) | 71.6 | 73.8 | 64/1, 63/4 | 0/0, 0/0 | 138.9, 135.2 | 37, 35 | 83.3/33.3/94.4/78.9/83.3; 89.5/58.8/100/70.8/83.3 |
| E7a: no check stage | 61.4 | 58.8 | 58/4, 49/2 | **7/0, 4/0** | 92.5, 83.9 | 25, 24 | 79.2/33.3/83.3/68.4/66.7; 84.2/47.1/78.6/37.5/83.3 |
| E7b: clean-vc split into vendor + category | 78.4 | 80.0 | 71/2, 65/1 | 0/0, 0/0 | **183.7, 175.9** | 49, 46 | 87.5/47.6/100/89.5/83.3; 84.2/58.8/100/83.3/83.3 |

### E7a: Ablation, check stage removed from E6b. REVERTED
- **Hypothesis:** the specialists now handle formats, so check may only cost time.
- **Result:** -10 to -15 points, and 4–7 duplicate ids kept (E6b: 0 on all 8 runs). About 35% faster. Fails "score doesn't drop and duplicates stay ~0". Stopped after 2 seeds because the failure was clear on both.
- **Correction to the E6b note:** without check, refused drops fall to 0–1. So in E6b the over-dropping (refused drops 39–60) comes almost entirely from the **verify/check stage**, as in E3a.
  - The referee's own line appended to every `map` request ('A junk row or a duplicate that should be removed gets "drop": true', pipeline.py:241) produces only a few legitimate drops of duplicate copies in the specialists. For example, clean-vc passed 56 → 54 rows on seed 1001 with no refusals.
  - Our prompts never ask the check stage to over-drop. Check-formats.md asks for drops of empty-id rows and later copies of an id; the referee refuses the rest.

### E7b: clean-vendor-category split into vendor-only, then category-from-vendor. REVERTED (time gate)
- **Hypothesis:** an even narrower vendor stage ("closest canonical name") raises vendor repair, and a category stage that only applies the vendor→category table raises category repair.
- **Change:** `clean-vc` replaced by `clean-vendor` + `clean-category` (both qwen2.5:3b, batch 5, no `{sample}`, same generator knowledge). The prompts are kept outside the repo.
- **Result:**
  - Highest scores so far (78.4, 80.0; +6.8 and +6.2 vs E6b on the same seeds) and only 1–2 broken cells.
  - The gain came mostly from category (+10.6, +12.5). Vendor rose on one seed (33.3 → 47.6) and stayed flat on the other (58.8).
  - **Team time 176–184 s with 46–49 requests**, over the ~150 s limit. That's structural (one more full-pass stage of 12 requests at about 3.7 s each), so more seeds can't change it.
- **Decision:** reverted under the agreed rule (time > ~150 s, and vendor improvement not clear). Stopped after 2 seeds.
- **Recorded for the write-up:** the score/time trade-off is real. +6.5 points for +43 s (+31%), same weights.

### Confounds to keep in mind (E6b onward)
- The specialist prompts leave out `{sample}`, so part of E6b's gain may come from shorter requests (max about 1,100 vs about 2,070 tokens), not from specialization alone.
- Every `map` request carries the referee's own drop line (pipeline.py:241). Every `verify` request carries the referee's own "flag / drop" line (pipeline.py:270). Neither can be changed from team.yml.

### E7c: E7b with the category stage at batch 10 (vendor stage unchanged). REVERTED; experiments stopped
- **Gate (agreed beforehand):**
  - at least +3 over E6b on the 4 tuning seeds
  - team time ≤ ~150 s
  - 0 duplicates and 0 junk kept
  - clean cards
  - then 4 of 4 wins on new seeds
- **Result:**

| seed | E6b | E7c | fixed / broken | dup / junk | team secs | requests | category stage secs (requests) |
|---|---|---|---|---|---|---|---|
| 20261120 | 71.6 | 72.7 | 71 / 7 | 0 / 0 | **186.0** | 43 | 51.2 (6) |
| 1001 | 73.8 | 77.5 | 64 / 2 | 0 / 0 | **176.4** | 41 | 43.3 (6) |

- Halving the category stage's requests didn't halve its time. Each reply is twice as long, and generation time depends on output tokens, not request count.
- The time gate fails structurally (about 180 s), so the run was stopped after 2 seeds.
- **Decision:** reverted. **E6b (8f3119f) is the final team.** No further experiments.

## Final card (Phase 3): name and comments only, then one default fight
- `team.yml`: `name: small-batches` → `route-junk-specialists`; the starter-era header comments were replaced with a description of the stages. Stages, prompts, models and batches are unchanged (verified: parsed `stages` identical to 8f3119f). New team sha `0a0a8794265b`.
- Plain `make fight` (PRESET=medium, ROWS=50, random seed 996020): **63.7 vs stock 38.5, +25.2**. verify_card against upstream main: PASS.
  - 2 of 3 junk rows kept: the junk model wrote `drop` into the cells of all-dash rows instead of adding the key. Same failure mode as on seed 7777, so E6a reduced it but did not remove it.
  - Not fixed, because experiments had closed.
- Previous default run of the same stages (seed 543413): 80.5 vs 63.4, +17.1.

## E8: Junk-stage glitch fix, measured with a micro-benchmark (time-boxed, after the final card)
- **Problem:** on the 996020 card the junk model wrote `drop` into the cells of all-dash rows instead of adding the key, so 2 junk rows were kept (10 broken cells).
- **Micro-benchmark:**
  - Each call goes through the referee's own code (`Runner._map` → `Otari.chat` with the team key, qwen2.5:3b, temperature 0.1, the referee's appended drop line), then the referee's drop rules.
  - A failure means a junk row survives. 20 calls per case.
  - Synthetic rows built from the four junk shapes in `fightnight/corrupt.py:_junk_row`, not from `data/`.

| case | E6a junk prompt (current) | E8 prompt (example format) |
|---|---|---|
| all-dash row ×1 | **20/20 kept** (all with `drop` written into cells) | 0/20 |
| all-dash rows ×3 | **19/20 kept** (all with `drop` written into cells) | 0/20 |
| header-like row ×1 | 0/20 | 0/20 |
| TOTAL row ×1 | 0/20 | 0/20 |
| all-empty row ×1 | 0/20 | 0/20 |
| mixed batch (all 4 shapes) | 0/20 | 0/20 |
| **total** | **39/120** | **0/120** |

- The glitch is systematic for batches made only of dash rows. It showed up in only 2 of 43 fights because the check stage also drops empty-id rows and usually rescues them.
- **Change:** `prompts/junk.md` now says to copy all six keys and add `"drop": true`, with one generic input/output example (placeholder values `"x"`, empty id). Nothing else changed.
- **Decision:** adopted (0/120, no regression on any shape).
- **New default card** (seed 306060): **87.2 vs stock 53.2, +34.0**, 0 broken, 0 junk and 0 duplicates kept, 137 s, 37 requests. verify_card: PASS. Team sha `e14feb734a61`. One draw.
