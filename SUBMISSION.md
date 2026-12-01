# Submission

Fill this in, commit it to your public repo, and link the repo on DoraHacks. Your email address
goes in the DoraHacks form, not here: this file is public.

## 1. Fight card

Final run of the committed team (`route-junk-specialists`, team sha `e14feb734a61`) with default settings only:
`make fight`, PRESET=medium, ROWS=50, random seed 306060, on a branch built on upstream `main`.
The organizers' `check-card` logic (`verify_card` against mozilla-ai `main`) returns **PASS**.

The card was produced on a local branch built on upstream history; the same team files on this repo's `main` produce the same team sha (`e14feb734a61`). Marcus confirmed on Discord that template-created repos are fine.

A single card is one draw; this one is a good draw. Here are the other results on seeds never used for tuning.
The earlier runs used the same stages and prompts except an older `prompts/junk.md`
(E6a; see E8 below). Some also ran under the starter name `small-batches`.

| run | junk prompt | seed | stock | team | Δ |
|---|---|---|---|---|---|
| **this card** | E8 (example format) | 306060 | 53.2 | 87.2 | **+34.0** |
| default run | E6a | 996020 | 38.5 | 63.7 | +25.2 (2 junk rows kept, the glitch E8 fixes) |
| default run | E6a | 543413 | 63.4 | 80.5 | +17.1 |
| untuned seeds (section 2) | E6a | 8181 / 9090 / 1234 / 5678 | 54.4 mean | 74.7 mean | +20.3 mean, won 4 of 4 |

That's 7 of 7 wins on seeds never used for tuning. (An earlier config, E3c, won only 2 of 4 on a different fresh set; see section 2.)

### Fight card: Otari Fight Night

**route-junk-specialists** beat the stock team by **+34.0 points**: net repair 87.2% vs 53.2% on 50 rows (59 messy, 94 problems), preset `medium`. Generated 2026-11-30T17:25:47+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

#### Machine

- OS: macOS 27.0 (arm64)
- CPU: Apple M4 Pro
- RAM: 24 GB
- GPU: Apple M4 Pro (unified memory)
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

#### Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 53.2% | **87.2%** (+34.0) |
| Problems fixed | 60 / 94 | 82 / 94 |
| Clean cells broken | 10 | 0 |
| Cells exactly right (reference) | 81.2% | 95.2% |
| Duplicates kept | 1 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 1 | 0 |
| Rows a model lost or garbled (kept as-is) | 9 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 35 | 46 |
| Request seconds (including failures) | 86.6 | 137.1 |
| Requests | 12 | 37 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 27.6 | 45.2 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 71.0%, vendor 23.5%, amount 100.0%, category 59.1%, note 57.1%

Repair rate per column, yours: date 93.5%, vendor 64.7%, amount 94.1%, category 86.4%, note 100.0%

#### Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 37 |
| Errors | 0 | 0 |
| Prompt tokens | 17690 | 33443 |
| Completion tokens | 6585 | 10293 |
| Avg gateway latency (ms) | 7199 | 3691 |
| Cost | $0.00 | $0.00 |

#### Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| junk | qwen2.5:3b | 1 | 2 | 1.5 | 0 | 0 |
| clean-vc | qwen2.5:3b | 12 | 57 | 43.4 | 0 | 0 |
| clean-dan | qwen2.5:3b | 12 | 56 | 43.1 | 0 | 0 |
| check | qwen2.5:3b | 12 | 56 | 49.1 | 0 | 0 |

##### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| junk | 316 | 118 | 1.0% | 1.1% | ollama: 1 |
| clean-vc | 9493 | 3348 | 29.4% | 31.7% | ollama: 12 |
| clean-dan | 8216 | 3276 | 26.3% | 31.5% | ollama: 12 |
| check | 15418 | 3551 | 43.4% | 35.8% | ollama: 12 |

Most request time: **check** (35.8%). Most tokens: **check** (43.4%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

#### Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 5080
- Answer-key check: no dataset ids or golden rows found in prompts

#### Reproduce

`TEAM=team.yml SEED=306060 PRESET=medium ROWS=50 make fight`. Messy file sha256 `a4ac71775d6a`. Team file sha256 `e14feb734a61`, stock `13571dac3037`.

## 2. Team

**One model, five stages, 1.93 GB.** Every stage runs `qwen2.5:3b`, the same weights as the stock team.
The gain comes from how the work is split, not from a bigger model.

```
split (route, plain code) ──"" id──► junk   (map, 1 request: mark junk rows drop)
   │ rows with an id pass through untouched
   ▼
clean-vc   (map, batch 5)  vendor → canonical name, category from vendor / synonyms
clean-dan  (map, batch 5)  date → YYYY-MM-DD, amount → 0.00, note → trimmed, unquoted
check      (verify, batch 5) format-only pass; drops empty-id rows and later copies of an id
```

### Why this split, with the evidence

Every claim below comes from controlled runs logged in [`experiments.md`](experiments.md). One change per experiment, the same 4 tuning seeds (20261120, 1001, 2002, 3003), and stock in the same fight. The noise is large: the stock team alone scored 33–55% on one seed across runs. So no single run counts as evidence.

| step | change | 4-seed mean net repair | what the logs showed |
|---|---|---|---|
| E0 | starter team.yml | 47.7 (3 seeds) | Most misses were cells the model never touched (vendor, category). Requests lost up to 5 of 5 rows. |
| E1 | clean prompt with generator knowledge (vendor list, vendor→category map, synonyms, date/amount/note rules) | 52.2 | Category and note repair rose on every seed. |
| E3a | **ablation: remove check** | **2.2** | 6–10 duplicate ids and 3–6 junk rows stayed. A duplicated id scores none of its repairs. |
| E3b | check prompt → format-only, with canonical lists | 56.5 | +10 fixed, -5 broken. |
| E3c | **route on empty id → 1-request junk stage** | **64.3** | Junk rows kept: 0 on all 4 seeds (before: 2/1/1/0, 5 broken cells each). The junk stage made 1 request on 3–6 rows, about 2 s. |
| E6a | junk prompt spells out the exact `"drop": true` key | 64.0 | Fixed a seen failure: the model wrote `drop:true` *into the cells* of a header-like junk row. |
| E6b | **clean split into two specialists** (vendor+category / date+amount+note) | **75.1** | Better on every seed. Broken 22→12, lost rows 47→9. Date/category/note +10–18 points each. |
| E7a | **ablation: remove check from E6b** | -10 to -15 | 4–7 duplicate ids kept again. Check still earns its time. |
| E7b/c | split vendor and category further | +6.5, but 176–186 s | Reverted: over the ~150 s time budget, and a bigger batch didn't save time (time follows output tokens). |
| E2, E4, E5 | batch 3/8 for clean; batch 10/15 or a clearer duplicate rule for check; all stages on qwen2.5:1.5b | ≤ baseline | Reverted. The 1.5b model never sets `drop`, so junk and duplicates all stay (8.0% and 1.2%, losing by 36–43). |
| E8 (run last, after the final team) | **junk prompt shows the exact output format with a generic example** | micro-benchmark, not 4 seeds | Junk rows kept per call fell from 39/120 to **0/120** (all-dash batches 39/60 → 0/60). See experiments.md. |

**Robustness on seeds never used for tuning** (8181, 9090, 1234, 5678; stock in the same runs):
team 73.6 / 73.4 / 73.1 / 78.5, mean **74.7**, spread 5.4. Stock mean 54.4. **Won all 4, mean margin +20.3** (range +7.7 to +29.0).
The team's score on new seeds matches its tuning-seed score (75.1). The previous config (E3c) only broke even on new seeds (Δ -1.3), which is why E6b was confirmed before it was adopted.

**Which stage made the difference.**
1. **check** is the dedup stage: removing it costs 10–60 points (E3a, E7a).
2. The **junk route** removes junk reliably for 1 request (E3c).
3. The **two specialists** give the biggest jump in cleaning quality (E6b, +11 points). A 3B model does better with a narrow job and a short prompt.

### Honest notes for the judges
- **Retired prompt:** `prompts/clean-kb.md` is kept for the record. It was the single clean prompt from E1–E3, before E6b split it into the two specialists, and the final team doesn't use it.
- **Where deduplication really comes from.** The check model marks many rows `"drop": true` (the card's "tried to delete (refused)" row: 30–60 per fight). The referee refuses every drop of a unique real row and honors only drops of empty-id junk and extra copies of an id (`fightnight/pipeline.py:207-231`). Removing check (E7a) drops refused drops to 0–1 and brings duplicates back. So deduplication in this team relies on that referee rule. Our prompts only ask for drops of empty-id rows and later copies of an id. We did not build a stage designed to over-drop.
- **The referee adds its own drop instructions.** Every `map` request gets 'A junk row or a duplicate that should be removed gets "drop": true' (`pipeline.py:241`), and every `verify` request gets the flag/drop line (`pipeline.py:270`). Team files can't change them.
- **Confound in E6b.** The specialist prompts leave out the `{sample}` reference rows, which halves tokens per request (about 1,100 vs 2,070). Part of the gain may come from shorter requests, not specialization alone.
- **The junk route uses one generator fact:** junk rows always have an empty id (`fightnight/corrupt.py`). A model still makes every drop decision; code only routes by id. Prompts hold only generator-level knowledge (lists, map, synonyms, formats, the 2026 year). No golden rows, no dataset ids. The answer-key check is clean on every card.
- **Cost:** 37 requests and 134–140 s of request time, against stock's 12 and 87–92 s. Weights are equal (1.93 GB), so net repair per GB is higher (45.2 vs 27.6 on this card; 33.0 vs 19.9 and 41.7 vs 32.8 on the two earlier default runs).
- **Tools:** I used Claude Code as a coding agent (allowed by the kit's AGENTS.md) to run the experiment loop, and I reviewed each decision. The feedback answers (section 3) and the video are my own.

### What I'd try next
- **Category without the time cost:** E7b's category-from-vendor stage added about +11 category points but about 45 s. Folding the table lookup into the check stage, which already reads every row, could keep most of the gain at no extra requests.
- **Separate the {sample} effect:** run E6b with `{sample}` restored in both specialists, to measure how much of +11 is specialization and how much is prompt length.
- **Deduplication that doesn't depend on over-dropping:** ordering, or a route that groups rows by id so copies land in the same request. The kit has no ordering stage, so this would be a feature request.
- **Vendor is still the weakest column** (about 50–67%). Swapped-letter typos are the hard case for a 3B model.

## 3. Feedback (the friction log)

Specific beats polite.

**Where did setup or the fight slow you down or break?** Steps to reproduce if you can.

> _To be written by the entrant._

**What did you look for in Otari (dashboard, logs, config) and not find?**

> _To be written by the entrant._

**Would you put Otari in front of your own local models after this? Why or why not?**

> _To be written by the entrant._

## 4. Video

Link to your screen recording, up to 3 minutes, with your voice: `make fight` running, your fight
card, and what you changed in `team.yml` and why.

> _Video link: to be added by the entrant._
