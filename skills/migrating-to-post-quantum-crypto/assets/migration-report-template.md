# Post-quantum migration report: <project>, <date>

<!--
Fill in every section. Write "none" where a section is empty, never delete it.
Every "why" cell cites a spec section, an RFC section, or a reference repo's file:line, or says UNVERIFIED.
Save it as docs/pqc-migration-report.md (or the project's docs folder) and commit it with the change.
-->

## 1. Summary

- **Post-quantum now:** <property: confidentiality / authentication / integrity, and of what>
- **Still classical:** <what, and why>
- **Not NIST-validated:** <protocols, formats, X25519 in FIPS mode, …>
- **Branch / commits:** <branch, first..last commit>

## 2. Decisions the user made

| Item | Options offered (category) | Chosen | Chosen by, date | NIST lowest / default | Source |
| --- | --- | --- | --- | --- | --- |
| e.g. KEM | ML-KEM-768 (3), ML-KEM-1024 (5) | ML-KEM-1024 | <user>, <date> | 512 / 768 | FIPS 203 Table 3; IR 8547 Table 5 |
| e.g. ML-KEM library, Android | mlkem-native via FFI (tier C); `pqcrypto` pure Dart (tier D) | mlkem-native v2.1.0 | <user, or "agent: user away">, <date> | n/a | `references/libraries.md` §1, §5 |
| e.g. old-client policy | hard cut; window until date; keep where negotiation is safe | window until <date> | <user>, <date> | n/a | `references/choosing-security-levels.md` §7 |

Values fixed by policy or by a peer, rather than chosen: <list, with the source>.

## 3. What changed, part by part

One row per part of the app. List every crypto-relevant file in the diff (`git diff --stat <base>..HEAD`).

| Part of the app | Files (`path:line`) | Before → after | Why (source) | Proved by (test name) |
| --- | --- | --- | --- | --- |
| e.g. service TLS | `internal/tls/config.go:42` | X25519 → X25519MLKEM768 | RFC 10024 §4.1; IR 8547 Table 4 | `TestHandshakeGroup0x11EC` |

## 4. Tests and evidence

- **NIST ACVP vectors:** <folders, parameter sets, ACVP-Server commit, pass/fail>
- **FIPS 203 §7.2 / §7.3 checks and implicit rejection:** <test names>
- **Interop:** <the implementations used, and the directions tested>
- **Wire and size measurements:** <what was measured, and where>
- **Adversarial and device rounds:** <the scenarios run>
- **Not run, and why:** <list>

## 5. Rollout and compatibility

- **Old clients and peers:** <their behaviour, and the message the user sees>
- **Data queued or stored across the upgrade:** <re-encrypted / re-sent / expires on date>
- **Downgrade protection:** <how a classical-only path is refused>
- **Steps that still need someone's approval:** <deploy, delete old keys or backups, publish>

## 6. What could be done better

Be specific. Each item: what, why it matters, the fix, and its size (S / M / L).

- **Higher-assurance options not taken:** <e.g. "ML-KEM-768 chosen; ML-KEM-1024 gives Category 5 for +384 bytes per key">
- **Remaining risks:** <e.g. classical authentication, ROM verifier, backups outside our control>
- **Shortcuts and deferred work:** <what was left, and why>
- **Libraries below tier A/B:** <each one, its tier, what's missing (audit, proof, FIPS), and the better-assured route not taken>
- **Deviations from NIST or Signal:** <each with its source>
- **UNVERIFIED claims to check:** <list>
- **Next review dates:** <IR 8547: deprecated after 2030, disallowed after 2035; drafts this depends on>

## 7. Sources

<Every document, RFC and reference-repo commit cited above, with links.>
