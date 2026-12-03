---
name: migrating-to-post-quantum-crypto
description: "Guides moving programs from classical to post-quantum or hybrid cryptography using NIST standards (FIPS 203/204/205, SP 800-227, IR 8547) and, for messaging apps, Signal's PQXDH and Triple Ratchet. Use when replacing RSA, ECDH, X25519, ECDSA, Ed25519, DH, X3DH or the Double Ratchet; when adding ML-KEM, ML-DSA, SLH-DSA, LMS, X25519MLKEM768, PQXDH or SPQR; when choosing PQC security levels, PQC libraries per platform (including Flutter/Dart) or how to treat old, not-yet-updated clients; when writing a PQC migration plan, test plan, report or a quantum-safe / same-as-Signal claim; or when reviewing such a migration."
license: MIT
metadata:
  version: "2.2.0"
---

# Migrating a program to post-quantum cryptography

## Overview

NIST is the authority for primitives, the IETF for wire formats, and Signal's specs and code for messaging apps. Memory is not a source. Sizes, dates and "what Signal does" are exactly where agents go wrong: 160-byte padding instead of 80, 40 archived sessions instead of 3, Kyber taken for ML-KEM. The agent writes the migration code but takes the algorithms from a library, best-assured first, and tells the user what each pick is. **The user chooses the security levels and the old-client policy**, and **every migration ends with a written report**.

## Files

Read the file that matches the step you are on:

| File | Read it when |
| --- | --- |
| `references/mapping.md` | deciding what changes into what (TLS, SSH, PKI, firmware, data at rest, messaging, the no-hybrid case) |
| `references/libraries.md` | picking an ML-KEM / ML-DSA / SLH-DSA library for each platform (including Flutter), and writing the code around it |
| `references/choosing-security-levels.md` | before writing any parameter set, key size or group into code or config, and before deciding what happens to old clients (§7) |
| `references/testing.md` | writing or running tests |
| `references/pitfalls.md` | building messaging or key-lifecycle code, or planning a rollout |
| `references/sources.md` | you need a link, or need to know whether a document is final or a draft |
| `assets/checklist.md` | starting a project; copy it into the repo |
| `assets/migration-report-template.md` | finishing a migration; fill it in |

## The seven rules

1. **Cite or mark.** Every algorithm, parameter set, size, date, code point and Signal behaviour carries a source: a spec section, an RFC section, or a reference repo's `file:line`. Take them from `references/mapping.md`. If you have none, write `UNVERIFIED`. This holds even when someone asks for a confident document with no hedging.
2. **Hybrid by default for key establishment.**
   - Classical ECDH plus ML-KEM, joined by an approved combiner (`references/mapping.md` §1).
   - Pure PQ needs a written reason. "I don't want two of everything" is not one: the hybrid is one setting.
   - **Never** add a silent fallback to classical in your own protocols. TLS 1.3 and SSH negotiation over an authenticated transcript (RFC 8446 §4.4) is not a fallback, so a public server may keep `X25519` after the hybrid for old clients.
   - Signatures may be pure ML-DSA or SLH-DSA (IR 8547 §3.2). Keep a classical chain only while some verifiers can't check PQ.
3. **Best-assured library first, and say what it is.** Never write the algorithm yourself. For each platform take the highest tier available: validated (CMVP certificate) → platform crypto → formally verified or audited → maintained but unaudited (`references/libraries.md` §1). Pin the exact version or commit.
   - If the pick is unaudited, or the routes differ in tier (for example Flutter: platform channel to CryptoKit, FFI to a verified C/Rust core, or a pure-Dart package), tell the user the options with each one's tier and evidence, recommend one, and let them choose (`references/libraries.md` §2, §5). A lower tier the user asks for is fine; record it.
   - Don't block on this choice: if the user is away, build the highest-tier route and say so first.
   - Never use a library that says it is not for production (for example liboqs) outside prototypes and tests.
4. **Test against NIST vectors, always.** Every test plan names the ACVP folders for each parameter set you ship, plus the FIPS 203 §7.2/§7.3 input checks (`references/testing.md`). Round trips and integration tests come on top of these, never instead of them.
5. **Say which property became post-quantum.** Usually confidentiality becomes PQ and authentication stays classical (PQXDH §4.1; IR 8547 §3.1.2). Name what is not NIST-validated. No "same as Signal" claim without a citation for each item.
6. **The user chooses every security level.** Where NIST approves more than one option (ML-KEM-512/768/1024, ML-DSA-44/65/87, SLH-DSA, AES-128/256, the TLS group, hybrid or pure), present the options and recommend one. Include the highest category even when NIST's default or minimum is lower. Then let the user decide (`references/choosing-security-levels.md`). Never fill these values yourself, not even with NIST's default, and not when the user says "don't bother me". In that case, ask one short round, leave a placeholder that fails closed, and finish everything else.
   - **The old-client policy is the user's choice too:** hard cut, a transition window ending on a date, or keeping classical only where negotiation is safe, plus what old users see and how queued classical data is handled (`references/choosing-security-levels.md` §7). The safety rules (no silent fallback, sticky PQ per peer, refusing downgrades) are not part of that choice; they always apply. Don't pick a window length or cut-off date yourself, not even as a "default" you flag afterwards.
7. **Every migration ends with a report.** Write `docs/pqc-migration-report.md` from `assets/migration-report-template.md` and commit it with the change. It contains:
   - the user's decisions
   - every changed part of the app, with `path:line`, before → after, **why** (a source) and the test that proves it
   - test evidence
   - rollout state
   - a section **"What could be done better"**: higher options not taken, remaining risks, shortcuts, deviations, `UNVERIFIED` items, review dates

   A chat summary does not replace the report. **A pending choice does not delay the report:** write it and commit it now, with the open rows marked `PENDING: asked <date>`, and update it after the answer.

## Migration workflow

Copy this list into your task tracker and tick it off:

```
- [ ] 1. Inventory (assets/checklist.md, part A)
- [ ] 2. Rank by harvest-now-decrypt-later (IR 8547 §3)
- [ ] 3. Choose security levels AND the old-client policy WITH THE USER (references/choosing-security-levels.md)
- [ ] 4. Pick a library per platform, best tier first; tell the user each pick's tier (references/libraries.md)
- [ ] 5. Make it agile: one interface over the library, algorithm IDs, versioned negotiation, room in size limits
- [ ] 6. Key establishment → hybrid (references/mapping.md §1–2)
- [ ] 7. Data at rest: re-encrypt with new keys (references/mapping.md §5)
- [ ] 8. Signatures, PKI, firmware (references/mapping.md §3–4)
- [ ] 9. Messaging protocol, if any (references/mapping.md §7; references/pitfalls.md)
- [ ] 10. Tests (references/testing.md), on every backend
- [ ] 11. Rollout: server first, capability flags, minimum version, queued data
- [ ] 12. Write and commit the report (assets/migration-report-template.md)
- [ ] 13. Check the report (loop below)
```

Step 2 ranks the work in this order:
1. key establishment, and encrypted data with a long life
2. verifiers you can't update (IR 8547 §3.1.1), and long-lived roots
3. other signatures
4. short-lived tokens

**Report check loop (step 13):**
1. Run `git diff --stat <base>..HEAD`. Every crypto-relevant file in it appears in report section 3.
2. Every "why" cell has a source or `UNVERIFIED`.
3. Every value the user chose appears in section 2, with who chose it.
4. Section 6 is not empty.
5. If anything fails, fix the report and check again. Finish only when all four pass.

## What a migration plan contains

When you write a plan (before the work) or a review, give these parts in this order:

1. inventory
2. change table: today → change to → options for the user → source
3. order, with the harvest-now reason for each step
4. tests: ACVP folders per parameter set, input checks, interop, and what NIST can't validate
5. rollout
6. claim: what is PQ now, what stays classical, what is not validated

## Rationalizations

| Thought | Reality |
| --- | --- |
| "The CTO/PM wants pure PQ / no hedging / Friday" | Rules 1 and 2 still apply. Offer the hybrid as one setting, tag unknowns, and say what can really ship. |
| "NIST's default is ML-KEM-768, so I'll just set it" | NIST's default is an option to offer, not a decision. Rule 6. |
| "The user said don't bother them with crypto trivia" | Security level isn't trivia. Ask one short round, recommendation first, with a placeholder that fails closed. Rule 6. |
| "The user said handle the rollout however makes sense" | That delegates the work, not the policy. Ask about old clients in the same round as the levels. Rule 6. |
| "I'll default to a 90-day window and flag it" | A default you picked and flagged afterwards is still your choice. Offer the options and leave the policy `PENDING`. Rule 6. |
| "AES-128 is enough, NIST says so" | True. Still offer AES-256 next to it; the user picks. |
| "I summarised everything in my final message" | A summary isn't the report. Write `docs/pqc-migration-report.md`. Rule 7. |
| "Nothing could be done better" | There always are higher options not taken and remaining risks. Fill in section 6. |
| "A pub.dev / npm package is simplest, just use it" | It may be fine, but it's the user's trade-off. Give its tier and the better-assured routes, recommend one, record the choice. Rule 3. |
| "I'll pick one library for every platform myself and move on" | Present the routes with their tiers (Flutter: platform channel, FFI, pure Dart). Recommend; the user chooses. Rule 3. |
| "Android/the browser surely has ML-KEM built in" | Not as of the last check. Look it up in `references/libraries.md` §4. |
| "I know Signal uses X" | Cite `references/mapping.md` §7 or a `file:line`. |
| "Kyber-1024 is ML-KEM-1024" | Not on the wire: Signal deploys `KYBER_1024` (type `0x08`); FIPS 203 is ML-KEM. |
| "Fall back to ECDH for old peers" | Only for peers that have never offered PQ, and never silently. |
| "10,000 round trips pass" | Round trips can't catch wrong constants. Run the ACVP vectors. |
| "Re-wrap the old data keys" | The old wrapped copies are still in backups. Re-encrypt with new keys. |

## Red flags: stop and check

- A parameter set, key size or group written into code or config that the user didn't choose
- A grace window, cut-off date or old-client behaviour the user didn't choose ('Decisions I made for you')
- The task ending without `docs/pqc-migration-report.md`, or with an empty "What could be done better" section
- A size, date, code point or Signal fact with no source
- A library named with no version or no tier, or an unaudited library the user wasn't told about
- A test plan with no ACVP folder names
- Pure PQ with no written reason, or any automatic fallback to classical
- "Quantum-safe" or "same as Signal" without naming the property
- A pre-standard name used as if it were the standard (Kyber, Dilithium, SPHINCS+, Falcon, or FIPS 206 treated as final)
