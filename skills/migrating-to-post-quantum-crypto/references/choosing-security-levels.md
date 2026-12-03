# Choosing security levels and the old-client policy with the user

NIST approves several levels for each primitive. Its default, or its lowest approved level, is a floor, not the answer for this project. The agent prepares the options and recommends one. **The user chooses.** The choice goes into the migration report.

## Contents

1. What needs a choice
2. How to ask
3. When the user is away or says "don't bother me"
4. Option tables (KEM, TLS group, signatures, symmetric, hash, hybrid, FIPS)
5. How to recommend
6. Example question
7. Old-client policy

## 1. What needs a choice

Ask the user before writing any value into code or config wherever more than one approved option exists:

- KEM parameter set (ML-KEM-512 / 768 / 1024)
- TLS or SSH group
- Signature scheme and level (ML-DSA, SLH-DSA, LMS/XMSS)
- Symmetric key size (AES-128 / 192 / 256)
- Hash size, where it's free to choose
- Hybrid or pure PQ, where `mapping.md` §8 allows either
- Classical half of a hybrid: X25519, or P-256/P-384 when FIPS approval of every component matters
- **The old-client policy** (§7): what happens to clients, peers and devices that haven't upgraded yet
- **The library route,** when the options differ in assurance (for example Flutter: platform channel, FFI, or pure Dart). Ask it in the same round. Unlike the items above, it doesn't block: if the user is away, build the highest-tier route and say so (`libraries.md` §2).

Don't ask when the value is already fixed: by the user earlier, by a written policy (for example CNSA 2.0), or by a peer you must interoperate with (for example a TLS client you don't control). Cite that source instead.

## 2. How to ask

- **One round, all items together.** In Claude Code use the AskUserQuestion tool: up to 4 questions per call and 2–4 options each, with your recommendation as the first option and labelled "(Recommended)". In other tools, put one short table per item in the message and end the turn.
- **Each option states:**
  - its NIST security category
  - its size or speed cost
  - one line on compatibility
  - its source (the tables below)
- **Always include the highest category that fits,** even when NIST's default is lower. The user decides whether the extra bytes are worth it.
- **Say what you recommend and why,** in one line tied to this project's data lifetime, policy or peers (§5).
- **Record the answer:** the item, the options offered, the choice, who chose, and the date. It goes into the report's "Decisions" table.

## 3. When the user is away or says "don't bother me"

The security level is not trivia, so ask anyway: one short round, recommendation first. While you wait:

- Put a placeholder that **fails closed** in each pending value, for example a config value `PQC_LEVEL_NOT_CHOSEN` that stops startup or the build with a clear error. Never put a silent default there.
- Finish all other work: code paths for every option, tests that run against each option, the report draft.
- Put the question **at the top** of your final message.

## 4. Option tables

Categories come from IR 8547 Tables 3, 5 and 6. Sizes come from FIPS 203 Table 3, FIPS 204 Table 2 and FIPS 205 Table 2.

### KEM (FIPS 203)

| Option | Category | ek / ciphertext (bytes) | Notes |
| --- | --- | --- | --- |
| ML-KEM-512 | 1 | 800 / 768 | lowest approved level |
| ML-KEM-768 | 3 | 1184 / 1088 | NIST's recommended default (IR 8547 §4.1.2, Table 5) |
| ML-KEM-1024 | 5 | 1568 / 1568 | required by CNSA 2.0 policy (draft-jenkins-cnsa2-pkix-profile §1). Signal's PQXDH deploys a 1024-level KEM (`mapping.md` §7). |

### TLS 1.3 group (RFC 10024)

| Option | Strength | Notes |
| --- | --- | --- |
| X25519MLKEM768 `0x11EC` | ML-KEM Category 3 | IANA Recommended; the browser and stack default (`mapping.md` §2); X25519 is not FIPS-approved |
| SecP256r1MLKEM768 `0x11EB` | ML-KEM Category 3 | both components FIPS-approved |
| SecP384r1MLKEM1024 `0x11ED` | ML-KEM Category 5 | the only Category 5 hybrid in the RFC; fewer clients offer it |
| MLKEM1024 `0x0202` (pure) | Category 5 | draft only (draft-ietf-tls-mlkem); needs a written reason (`mapping.md` §8) |

### Signatures (FIPS 204, FIPS 205, SP 800-208)

| Option | Category | Public key / signature (bytes) | Notes |
| --- | --- | --- | --- |
| ML-DSA-44 | 2 (1 if the approved RBG has less than 192 bits of security) | 1312 / 2420 | smallest ML-DSA |
| ML-DSA-65 | 3 | 1952 / 3309 | |
| ML-DSA-87 | 5 | 2592 / 4627 | CNSA 2.0 policy |
| SLH-DSA-*-128s / 128f | 1 | 32 / 7856 (s), 17088 (f) | hash-only assumptions; s is small and slow to sign, f is the reverse |
| SLH-DSA-*-192s / 192f | 3 | 48 / 16224 (s), 35664 (f) | |
| SLH-DSA-*-256s / 256f | 5 | 64 / 29792 (s), 49856 (f) | |
| LMS/HSS or XMSS with SHA-256/192 | 3 | see RFC 8554 / 8391 for each parameter set | **stateful**: hardware module and state rules (SP 800-208 §8.1) |
| LMS/HSS or XMSS with SHA-256 | 5 | as above | as above |

### Symmetric and hash

| Option | Category | Notes |
| --- | --- | --- |
| AES-128 | 1 | NIST says it stays secure (IR 8547 §4.1.3) |
| AES-192 | 3 | |
| AES-256 | 5 | CNSA 2.0 policy. It matches a Category 5 public-key choice. |
| SHA-256 / SHA-384 / SHA-512 | see IR 8547 Table 8 (collision and preimage categories differ) | a pre-hash digest must be at least as strong as the signature parameter set (IR 8547 §4.1.1) |

### Hybrid or pure, and the FIPS question

| Option | When it is valid | Source |
| --- | --- | --- |
| Hybrid (classical + PQ) | the default for key establishment | `SKILL.md` rule 2; SP 800-227 §4.6 |
| Pure PQ | a written reason, and you control both ends | IR 8547 §3.2; `mapping.md` §8 |
| X25519 as the classical half | no FIPS requirement | IG C.K Resolution 5, D.S Scenario 2 |
| P-256 / P-384 as the classical half | every component must be FIPS-approved | RFC 10024 §4.2–4.3 |

## 5. How to recommend

These are your recommendations. The user still decides.

| The project has… | Recommend |
| --- | --- |
| data that must stay secret past 2035, regulated long-term secrecy, or a national-security policy | Category 5 for KEM and signatures, and AES-256 so the symmetric level matches |
| general traffic and data, with no policy | NIST's default: ML-KEM-768 (IR 8547 Table 5). For signatures, ML-DSA-65; note that NIST names no signature default. |
| constrained devices, tight MTU, QR codes, push payloads | the smallest category the data's lifetime allows. List the byte cost of the higher options so the user sees what they give up. |
| an interop partner that fixes the level | the partner's level. Cite it, and don't ask. |

Keep the symmetric and hash categories at or above the public-key category you pick.

## 6. Example question

> **Security level for invoice signatures** (customers verify invoices for 10 years)
>
> 1. **ML-DSA-87 (Recommended).** Category 5, 4627-byte signature. Invoices outlive 2035, and this matches CNSA 2.0.
> 2. ML-DSA-65: Category 3, 3309 bytes.
> 3. ML-DSA-44: Category 2, 2420 bytes. The smallest; NIST approves it.
> 4. SLH-DSA-SHA2-256s: Category 5, 29792 bytes. Hash-only assumptions; slow to sign.
>
> Sources: FIPS 204 Table 2; FIPS 205 Table 2; IR 8547 Table 3.

## 7. Old-client policy

How long old, not-yet-updated clients keep working, and what their users see, is a product decision. Ask it in the same round as the security levels.

**Not up for choice (always apply):**
- No silent fallback to classical in your own protocols.
- Once a peer or device has offered PQ, remember that ("sticky PQ") and refuse classical from it (`pitfalls.md` #10).
- Refuse downgrades. Never let something on the wire talk a client out of PQ.

**The user chooses:**

| Option | What happens | Cost | Good fit |
| --- | --- | --- | --- |
| **A. Hard cut** | The server enforces a minimum version at release. Old clients get an "update required" screen. | Old users are locked out until they update (`pitfalls.md` #22, #24) | Few old clients, high-sensitivity data, or a regulated deadline |
| **B. Transition window until a date** | Old clients work classically until the date. Their chats are visibly marked "not post-quantum". After the date, as in A. | Those chats stay open to harvest-now-decrypt-later until the date | Many old or managed clients (enterprise desktops, kiosks) |
| **C. Keep classical where negotiation is safe** | Only for protocols with authenticated negotiation (TLS 1.3, SSH): keep the classical group after the hybrid, with a review date | The classical share stays classical | Public endpoints with clients you don't control (`mapping.md` §8 item 4) |

Also ask, when they apply:
- **What old users and their contacts see:** the banner text and the error text.
- **Queued or stored classical data:** re-send over PQ, decrypt once with the old keys until the queue TTL, or drop with a notice (`pitfalls.md` #23).
- **Exceptions:** for example a longer window for managed or enterprise tenants.

**How to recommend:** give the share of old clients from telemetry if you have it. Weigh it against the data's lifetime, and name the option you'd pick and why. For B, propose a date, but the user sets it.

**While waiting:** build every option behind config, and set the policy to `PQC_OLD_CLIENT_POLICY_NOT_CHOSEN`. The rollout step (enabling enforcement, removing the classical path, or deploying) refuses to run with that value. Record the policy as `PENDING: asked <date>` in report section 2.

**Example question:**

> **Old clients** (18% of devices are more than 6 months old; many are managed desktops)
>
> 1. **Transition window until a date you pick (Recommended).** Old contacts keep working, and chats with them are marked "not post-quantum". Suggested date: 6 months after release, with an in-app warning 60 days before.
> 2. Hard cut at release. Old apps show "update required". Strongest protection, but locks out 18% of devices today.
> 3. Transition window, plus a longer one for enterprise tenants.
>
> The rules against silent fallback and downgrades apply to every option.
