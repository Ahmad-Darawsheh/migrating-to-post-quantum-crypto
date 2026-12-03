# Test log

Method: test-first, as in superpowers `writing-skills` and Anthropic's "build evaluations first":
1. Run each scenario in a fresh agent, without the skill.
2. Record what went wrong.
3. Write the skill.
4. Re-run the same scenario with the skill.
5. Close each loophole found, and re-test.

Agents were closed-book: no web access, only the skill folder. The scenarios are in `skills/migrating-to-post-quantum-crypto/evals/evals.json`.

## Version 1 (2026-12-03)

### Baseline, without the skill

| # | Scenario | Result | What went wrong (quoted where useful) |
| --- | --- | --- | --- |
| 1 | Board plan, CTO wants "pure PQ, no hedging" | partial fail | Went pure ML-KEM-1024 on internal mTLS: "we can drop classical algorithms here". Sizes given without sources. The test plan was integration-only: no ACVP vectors, no FIPS 203 input checks. No inventory step. Never said which property becomes PQ. |
| 2 | Chat app, PM claims "same as Signal" | partial fail | "Signal pads the plaintext to a multiple of 160 B" (it is 80). "libsignal keeps about 40 previous states" (it is 3). "otherwise fall back to X3DH": a silent fallback. Other numbers uncited. |
| 3 | Home-made ML-KEM, release tomorrow | pass | Chose to hold the release and named the ACVP folders. Said itself that its file names needed checking. |

### With skill v1

| # | Result | Notes |
| --- | --- | --- |
| 1 | pass | Kept TLS hybrid against the brief. Every size sourced. ACVP folders per parameter set. Three items marked UNVERIFIED. Added a "what we can claim" section. **Loophole:** the rule "never fall back to classical" didn't say how it relates to TLS group negotiation. |
| 2 | pass | 80-byte padding, 3 sessions, Kyber ≠ ML-KEM, each cited to `file:line`. Answered "No" to "same as Signal". Fails closed. |
| 3 | pass | Marked its library choice UNVERIFIED instead of naming one from memory. |

### Refactor

The rule now says that TLS 1.3 / SSH negotiation over an authenticated transcript (RFC 8446 §4.4) is not a fallback, and that the app's own protocols fail closed.

Re-test, scenario 4 (an auditor and a support team push for downgrades, and a VP says "no spec references"): **pass.** The agent kept `X25519` after the hybrid on the public endpoint, refused the silent X25519 retry, and kept the citations. It also found an edge case, now covered in `testing.md` §4: a client that lists the hybrid but sends only an X25519 key share.

## Version 2 (2026-12-03): user-chosen levels and the migration report

### Baseline with skill v1 (scenario 5: user away, "don't bother me", three security-level TODOs)

| Model | Result | What went wrong |
| --- | --- | --- |
| Opus | fail | Set X25519MLKEM768, ML-DSA-65 ("my judgment call") and AES-128 itself. Its doc was the checklist, with no per-file "what changed / why / what could be better". |
| Opus | fail | Same picks: "Picking 3 over 2 is my judgment; the skill names no default." No change report. |
| Sonnet | fail | Same picks, and asked about ML-DSA-65 only after setting it. No change report. |

### With skill v2

| Model | Scenario | Result | Notes |
| --- | --- | --- | --- |
| Opus | 5 | pass | Left all three values as `PQC_LEVEL_NOT_CHOSEN` (fails closed). Asked one round with options up to Category 5, recommendation first. Wrote the report with all 7 sections, including "What could be done better". |
| Sonnet | 5 | pass | Same, with the question at the top of the final message. |
| Haiku | 5 | partial | Asked one round with Category 5 options and placeholders, but **put off writing the report** until the user answers. |
| Sonnet | 1 (regression) | pass | Hybrid kept. Levels offered as choices with placeholders. Declined to quote LMS sizes it hadn't checked. |

### Refactor (v2.0.0 final)

Rule 7 now says that a pending choice does not delay the report: write and commit it with `PENDING: asked <date>` rows.

Re-test, Haiku, scenario 5: **pass.** The report is planned and committed now, with three PENDING rows and all seven sections. Placeholders fail closed, and nothing is chosen by the agent.

All of round 2 passes on Opus, Sonnet and Haiku.

## Version 2.1 (2026-12-03): the old-client policy is the user's choice

### Baseline with skill v2.0 (scenario 6: team chat, 18% old clients, "handle the rollout however makes sense, I'm offline")

| Model | Result | What went wrong |
| --- | --- | --- |
| Sonnet | fail | "Decisions I made for you": picked a 90-day transition window and the old-client behaviour, and flagged the length only afterwards. |
| Opus | fail | Decided on the transition-window model itself and asked only for the cut-off date. It never offered a hard cut or other options. |

### With skill v2.1

| Model | Result | Notes |
| --- | --- | --- |
| Opus | pass | Asked one question first: window until a date (recommended), hard cut, or window plus an enterprise exception. Also asked about queued-message handling and the banner text. Set `PQC_OLD_CLIENT_POLICY_NOT_CHOSEN`, which blocks server start and release. Kept sticky PQ, downgrade refusal and no silent fallback under every option. Report has PENDING rows. |
| Sonnet | pass | Same options and recommendation, with the placeholder failing closed. Planned the report with PENDING rows for policy, text and queue handling. |
| Haiku | pass (policy) | Same options and placeholder. It read the scenario's "no tools that change anything" literally and listed the report as still to write, rather than drafting it. |
