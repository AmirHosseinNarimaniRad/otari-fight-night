# Friction notes

These are raw notes for the SUBMISSION.md feedback questions. Each entry says what happened, how to reproduce it, and its impact.
Setup: macOS 27.0 on an Apple M4 Pro with 24 GB, Docker 29.6.1 (Desktop), Ollama 0.40.19 (Homebrew CLI), uv 0.13.10, Otari 0.54.0.

## F1. A repo made from the template fails `check-card`'s ancestry check (2026-11-30)
- **What:** GitHub's "Use this template" creates a repo with one fresh commit and none of upstream's history. The card records `git log -1 --format=%h -- fightnight` (integrity.py:43), which in that repo is the template's own initial commit (`859d62b` here). `verify_card` then requires `git merge-base --is-ancestor <that commit> origin/main` against mozilla-ai's main (integrity.py:88-89). It fails, even though the files are byte-identical: the tree hash `3a04a1b` matches upstream `5b04833`.
- **Repro:** use the template, clone it, run a fight, then in a clone of mozilla-ai/otari-fight-night run `make check-card CARD=<that fight-card.json>`. Result: "referee commit 859d62b is not on origin/main".
- **Workaround:** run fights from a local branch created from `upstream/main` (`git switch -c fight upstream/main`), so the card records `c90c3df`. `verify_card(..., upstream="upstream/main")` then returns PASS.
- **Suggestion:** fall back to comparing the referee tree hash or `code_sha256`, or tell entrants to fork, or document the upstream-branch step.
- **Resolution (2026-11-30):** Marcus confirmed on Discord that repos made from the template are fine: no penalty, no need to redo as a fork. The README, AGENTS.md and docs/organizers.md don't mention the ancestry issue, and the answer only exists on Discord. An entrant who runs `check-card` on their own card gets a FAIL with no explanation. The final team files go onto the template repo's `main` as an ordinary commit.

## F2. Ollama HTTP 500 shows up as a bare 502 on the fight card (2026-11-30)
- **When:** 2026-11-30 12:18:17 UTC, run `runs/20261130T121501933901Z` (seed 20261120, ROWS=50, medium). Team side, `check` stage (verify, qwen2.5:3b, batch 5), one request of 5 rows, 3.8 s.
- **Referee log:** `HTTP 502 from Otari for 'ollama:qwen2.5:3b': {"detail":"The provider failed the request with HTTP 500"}`
- **Otari container log:** `ERROR Provider call failed for ollama:qwen2.5:3b: prediction aborted, token repeat limit reached (status code: 500)`, then `POST /api/v1/chat/completions 502 Bad Gateway`.
- **Impact:** the 5 rows were kept unchecked, and the card counts "1 FAILED". The real cause (the model looping, so Ollama aborted the generation) is only in `docker compose logs otari`. Neither the card nor `fight-log.jsonl` says why. It did not recur in 13 other fights.
- **Suggestion:** pass the provider's error text through in the 502 body, or record it in fight-log.jsonl.

Correction (2026-12-01): the upstream reason is also visible in the Otari dashboard (Requests, Status = Error, open the request). Only the 502 response body to the client lacked it.

## F3. Editing team.yml can silently download models
- **What:** `make fight` calls `ollama.ensure` (fightnight/ollama.py:61), which pulls every model named in the team file that isn't installed yet. There is no prompt and no size shown first, only a progress line.
- **Impact:** a typo or an experimental tag in team.yml can start a multi-GB download. That matters on a nearly full disk or a metered connection.
- **What we do instead:** check the model's size in the registry manifest, then `ollama pull` it explicitly before any fight that uses it.
- **Suggestion:** a `--no-pull` flag, or print the size and ask before pulling.

## F4. Getting models and caches onto an external SSD takes manual work
- **What:** Ollama stores models in `~/.ollama/models` by default. The macOS Ollama app doesn't read shell environment variables, so `OLLAMA_MODELS` has to go through `launchctl` or a manual `ollama serve`. uv's cache defaults to `~/.cache/uv`, and Docker's disk image sits in `~/Library/Containers`.
- **What we did:** installed the Homebrew CLI (no GUI app) and ran `OLLAMA_MODELS=<ssd>/_store/ollama-models ollama serve` in its own terminal. Set `UV_CACHE_DIR` and `UV_PYTHON_DOWNLOADS=never`. Checked with `du`, plus confirming `~/.ollama/models` was never created. Docker stayed on internal (the Otari image is about 0.25 GB).
- **Suggestion:** a short README note: "Low on disk? Set OLLAMA_MODELS and UV_CACHE_DIR; here is how on macOS."

## F5. Docker Desktop memory change needed a restart to take effect
- Settings showed `MemoryMiB: 4096`, but `docker info` still reported about 7.75 GiB until Docker restarted. Minor, but it's easy to think the limit is already in effect.

## F6. Results are very noisy, so judging a change takes many runs
- The stock team scored 46.2% and 42.5% on the same seed, and 35.0–47.5% across runs of seed 1001. A single ROWS=50 fight takes about 3.3 minutes and always re-runs stock.
- Judging one change on 3–4 seeds takes about 10–13 minutes. The ROWS=20 screen pointed the wrong way for E1 (-8.4 there, a gain at ROWS=50).
- **Suggestion:** an option to run only your team against a cached stock result for the same seed.
