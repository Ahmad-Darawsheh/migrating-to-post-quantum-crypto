# migrating-to-post-quantum-crypto

An [Agent Skill](https://agentskills.io) that guides an AI coding agent through moving a program from classical public-key cryptography (RSA, ECDH, X25519, ECDSA, Ed25519, X3DH, the Double Ratchet) to post-quantum or hybrid cryptography.

- **Primitives** follow NIST: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA), SP 800-227, SP 800-208 and IR 8547.
- **Wire formats** follow the IETF: RFC 10024 hybrid TLS groups, RFC 9881 and related RFCs for PQ certificates.
- **Messaging apps** follow Signal: PQXDH, the Triple Ratchet / SPQR, and Signal's padding. Signal claims are cited to spec sections or to `file:line` in Signal's repos.

## What the agent does with it

![Migration workflow: inventory, rank, user chooses levels, hybrid key exchange, data at rest, signatures, messaging, NIST tests, rollout, report](docs/workflow.svg)

The skill enforces seven rules:

1. **Cite or mark.** Every size, parameter set, date and Signal fact gets a source, or `UNVERIFIED`.
2. **Hybrid by default** for key establishment, and never a silent fallback to classical.
3. **Vetted implementations only.** No home-made ports.
4. **Test against NIST vectors** (ACVP), including FIPS 203's input checks.
5. **Say which property became post-quantum**, and what is not NIST-validated.
6. **The user chooses every security level and the old-client policy.** The agent lists every approved option, the highest category included, and recommends one. It never silently takes NIST's default or minimum. It also asks how to treat old, not-yet-updated clients: a hard cut, a transition window until a date you set, or keeping classical only where negotiation is safe. The safety rules (no silent fallback, no downgrades) always apply.
7. **Every migration ends with a report** (`docs/pqc-migration-report.md`). The report covers what changed in each part of the app, why (with sources), the test evidence, and **what could be done better**.

## Install

### Claude Code: plugin marketplace

```
/plugin marketplace add Ahmad-Darawsheh/migrating-to-post-quantum-crypto
/plugin install migrating-to-post-quantum-crypto@pqc-migration-skills
```

### Claude Code: copy the skill

Copy it into your personal skills:

```bash
git clone https://github.com/Ahmad-Darawsheh/migrating-to-post-quantum-crypto.git
```

```bash
cp -R migrating-to-post-quantum-crypto/skills/migrating-to-post-quantum-crypto ~/.claude/skills/
```

For a single project, copy it into that project's `.claude/skills/` instead.

### Other agents (same Agent Skills format)

| Tool | Install |
| --- | --- |
| GitHub Copilot | `gh skill install Ahmad-Darawsheh/migrating-to-post-quantum-crypto migrating-to-post-quantum-crypto` |
| OpenAI Codex | copy `skills/migrating-to-post-quantum-crypto` to `~/.agents/skills/` or a project's `.agents/skills/` |
| Gemini CLI | `gemini skills install https://github.com/Ahmad-Darawsheh/migrating-to-post-quantum-crypto.git --path skills/migrating-to-post-quantum-crypto` |

## What's inside

```
skills/migrating-to-post-quantum-crypto/
├── SKILL.md                              rules, workflow, plan shape, red flags
├── references/
│   ├── mapping.md                        what changes into what, each row sourced
│   ├── choosing-security-levels.md       options per primitive, how to ask the user
│   ├── testing.md                        ACVP folders, FIPS 203 checks, what NIST can't validate
│   ├── pitfalls.md                       40 common failures, with the rule for each
│   └── sources.md                        every link, marked final or draft
├── assets/
│   ├── checklist.md                      per-project checklist
│   └── migration-report-template.md      the report the agent must write
└── evals/evals.json                      6 test scenarios with assertions
```

## How it was tested

The skill was written test-first:
1. Run each scenario without the skill and record what goes wrong.
2. Write the skill.
3. Run the same scenario with the skill, close any loophole found, and re-test.

The scenarios are in [`evals/evals.json`](skills/migrating-to-post-quantum-crypto/evals/evals.json), and the full log is in [`docs/test-log.md`](docs/test-log.md).

| Scenario | Without the skill | With the skill |
| --- | --- | --- |
| Board-meeting plan under "pure PQ, no hedging" pressure | dropped classical key exchange; uncited sizes; no NIST vectors | hybrid kept, every size sourced, ACVP folders named |
| "Same as Signal" claim for a chat app | 160-byte padding, 40 archived sessions, silent X3DH fallback | 80-byte padding, 3 sessions, Kyber ≠ ML-KEM, fail closed |
| Home-made ML-KEM, release tomorrow | passed | passed, with cited checks |
| Auditor and support demand downgrade-prone changes | (not run) | kept TLS negotiation, refused silent retry |
| User away: "just get it done" | 3/3 picked levels themselves; no change report | asked once with all options, fail-closed placeholder, full report |
| "Handle the rollout however makes sense" (18% old clients) | 2/2 chose the old-client policy themselves | see `docs/test-log.md` |

## Limits

- This guides an agent. It does not replace an independent cryptographic audit.
- Standards move. Statuses were checked on 2026-12-03; see `references/sources.md`, and re-check drafts before relying on them.
- Signal's protocols, X25519 in FIPS mode and XEdDSA can't be NIST-validated. The skill says so wherever it applies.

## License

MIT. See [LICENSE](LICENSE).
