# CLAUDE.md — Yardstick

Eval harness that sits on top of AI projects' own evals: one run format, baselines, side-by-side compare, and CI gates that fail on regressions. Python CLI (`yardstick`, managed with `uv`) plus a GitHub Action (`action.yml`). Deploys nothing. Sibling of [Switchyard](https://github.com/shanelabountyai/switchyard): Yardstick measures quality, Switchyard governs spend.

## Read first
1. `NEXT.md` — session state; the top section is the latest run.
2. `docs/DECISIONS.md` — **authoritative decision log (D-1 onward)**. A decision there outranks the PRD.
3. `docs/PRD.md` (what), `docs/prds/` (review-fix PRDs A–I), `docs/reviews/` (five-lens review).

## Decisions: where they live and how to add one
- Every product or run decision gets the next `D-` row in `docs/DECISIONS.md`: problem, options, decision, how to change it.
- If a question is already answered there, follow it. Do not ask Shane again.
- **Decisions made in chat:** when Shane decides something outside this repo, the next session records it there (who, when, the options) before building on it.

## Run policy
- Branch + PR, never commit to `main`, never force-push. Merge if green (D-93): when every condition there holds, merge with a merge commit; otherwise leave it for Shane.
- No live model calls and no API key in cloud sessions or CI; the live judge (`--judge anthropic:...`) is Shane's step, by hand.
- Never print a secret. If a gate fails, fix the cause or stop and report; never loosen a gate, skip a test or edit an expected value to get green.
- End every session by updating `NEXT.md`: built, decided, left open, gate output.

## Commands (the CI gate)
`uv sync --locked` · `uv run ruff check .` · `uv run ruff format --check .` · `uv run mypy` · `uv run pytest` · `bash examples/make-example.sh && git diff --exit-code examples/`

## Morning pickup (after an overnight cloud run)
1. Read the run's PR and the top section of `NEXT.md`: what was built, decided and left open, and the gate output.
2. **Clean, green, no open questions:** nothing to do; merge-if-green handles it (D-93). No need to pull it down.
3. **Needs judgment, checks failed, or it touches deploy or secrets:** pick it up locally. `git fetch`, check out the PR branch in VS Code, start Claude Code. It reads this file and `NEXT.md`, so it continues on the same branch and PR.
4. Make the decisions in that local session, not in chat, and record each one in `docs/DECISIONS.md` so tonight's run builds on it.
