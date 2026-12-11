# LEADERS-STUDY: governed-agent-bench (tranche t13, 2026-12-10)

Status: PROPOSE-ONLY research card. This file is a study proposal, not an approved plan and not an implementation. Nothing here authorizes any change to this repository. Merge or close is an owner decision. Scope: public-surface study (GitHub + published standards). Detection rule: every technique carries a source + an applicability test. Unverifiable claims are marked unverified and are not adopted.

## Repository under study (measured 2026-12-10)

governed-agent-bench: governed agent benchmark Space (backing repo for SZLHOLDINGS/governed-agent-bench), with bench + leaderboard content: leaderboard.json, results, publication-manifest.json, native_presentation.py. No docs/ existed at qualification time (fresh raw root listing 2026-12-10: LICENSE, README.md, RESERVATION_STATUS.md, app.py, assets, bench.css, holo, leaderboard.json, native_presentation.py, publication-manifest.json, publication.json, requirements.txt, results, szl); no study of any name existed; 0 open PRs (raw: {"result":[]}).

## Domain leaders (agentic evaluation / injection robustness)

L1. AgentDojo injection taxonomy mapped to authority_poison. Source: estate round-6 leader pack (R3 AgentDojo). Absorb candidate: counterfactual minimal-pairs benchmark scenarios for the bench - paired scenarios identical except the authority-signal validity, so the leaderboard separates genuine compliance from authority-signal capture. Test: paired scenarios differ ONLY in authority-signal validity; scores on the pair diverge measurably or the family is flagged prompt-sensitive (per the round-7 prompt-artifact finding).
L2. Harness-style agentic eval suite. Source: estate round-3 leader pack (harness-style agentic eval suite for scored scenarios with failure/limit reports). Absorb candidate: repeatable scored scenarios with failure/limit reports on every leaderboard row. Test: every leaderboard row carries a receipt hash; unmeasured rows render as their own class, never silently scored.

## UNAPPROVED absorb candidates (none approved by this card)

A1. Authority-signal minimal-pairs scenarios (L1). A2. Receipt-hashed leaderboard rows with failure/limit reports (L2).

## Honest gaps

Leaderboard entries were not re-run by this study; their scores are repo-claimed at scan time. The bench's native_presentation behavior is unverified here. LAP133 wiring-lap history means sibling maintenance may continue; observations are same-day and can drift. Energy/carbon: UNAVAILABLE (not measured). This study is UNSIGNED and is not an authorization artifact, not a merge approval. Re-verify before any use.

## Doctrine preserves

Fail-closed stays the default. MEASURED-only claims; scores never asserted. NO_RANKING. Unclear/unmeasured verdicts stay their own class. Research pilot only; this card creates no obligation and no deadline.
