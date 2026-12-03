# What to change into what

Every row cites its source. NIST covers primitives, the IETF covers wire formats, and Signal covers messaging. If you need a row that isn't here, find its source before you write it. Otherwise mark it `UNVERIFIED`.

Wherever a row offers more than one level (512/768/1024, 44/65/87, AES-128/256, the TLS group), **the user picks the level** (`choosing-security-levels.md`). The rows name the options; they don't decide.

Abbreviations:
- **IR 8547** means the final, October 2026 version.
- **IG** means the FIPS 140-3 Implementation Guidance, updated 2026-11-20.
- `file:line` references point to the checkouts listed in `sources.md`.

## Contents

1. Key establishment (any protocol)
2. TLS, SSH, HPKE
3. Signatures, certificates and PKI
4. Code and firmware signing
5. Data at rest
6. Symmetric and hash primitives
7. Messaging apps (Signal-style)
8. When no hybrid option exists

---

## 1. Key establishment (any protocol)

| Today | Change to | Source |
| --- | --- | --- |
| ECDH, X25519, finite-field DH, RSA key transport | **Hybrid**: classical ECDH + **ML-KEM**, both secrets fed to one approved KDF. The user picks 512 / 768 / 1024 (`choosing-security-levels.md`). | 768 is NIST's recommended default (IR 8547 §4.1.2, Table 5), but it is still the user's choice. Classical key establishment is deprecated after 2030 and disallowed after 2035 (IR 8547 Table 4). |
| Same, where a policy fixes Category 5 (for example CNSA 2.0), or where you match Signal's PQXDH | Hybrid with **ML-KEM-1024**, fixed by the policy (cite it; no question needed) | FIPS 203 §8, Table 3. Signal deploys a 1024 KEM in PQXDH: `Signal-Android: app/.../crypto/PreKeyUtil.java:191` |
| "Hash the two secrets together" | An **approved combiner**: SP 800-56C Rev 2 (one-step or two-step), with both ciphertexts and both encapsulation keys in FixedInfo | SP 800-227 §4.6.1–4.6.3. `KDF(K1‖K2)` alone does not keep IND-CCA (§4.6.3). The composite `Z′ = Z‖T` is allowed even when T comes from a non-approved or disallowed algorithm, and so is the reverse order `Z′ = T‖Z` (IR 8547 §3.2.1). Either order works, but the protocol spec must fix one (IR 8547 §3.2.1 footnote 1); pin it with a known-answer test. |
| ML-KEM-512 | Avoid unless constrained; it is Category 1 | FIPS 203 §8; IR 8547 Table 5 |

Sizes in bytes (FIPS 203 §8, Table 3):

| | ek | dk | ciphertext | shared secret |
| --- | --- | --- | --- | --- |
| ML-KEM-512 | 800 | 1632 | 768 | 32 |
| ML-KEM-768 | 1184 | 2400 | 1088 | 32 |
| ML-KEM-1024 | 1568 | 3168 | 1568 | 32 |

Two notes for FIPS mode:
- X25519 is **not approved** (IG C.K Resolution 5; SP 800-186 §3.1.4, Table 2; SP 800-56A Rev 3 App. D).
- X25519MLKEM768 is still allowed as a hybrid. X25519 counts as "non-approved, no security claimed", and ML-KEM carries the approval (IG D.S Scenario 2). If every component must be approved, use **SecP256r1MLKEM768** or **SecP384r1MLKEM1024**.

## 2. TLS, SSH, HPKE

| Today | Change to | Source |
| --- | --- | --- |
| TLS 1.3 ECDHE (x25519, secp256r1) | **X25519MLKEM768**, group `0x11EC` (IANA Recommended = Y). ML-KEM comes first: the client share is 1184 + 32 bytes, the server share 1088 + 32. | RFC 10024 §4.1, §7.1 |
| TLS that must be FIPS-approved end to end | **SecP256r1MLKEM768** `0x11EB` or **SecP384r1MLKEM1024** `0x11ED` (ECDHE first) | RFC 10024 §4.2–4.3, §7.2–7.3 |
| Old Kyber draft groups `0x6399` / `0x639A` | Remove them. IANA marks them "D" (discouraged). | RFC 10024 §7.4 |
| TLS 1.2 | TLS 1.3. The hybrid groups exist only in 1.3. Federal systems must support TLS 1.3 by 2030-01-02. | RFC 10024; IR 8547 final (EO 14412 / OMB M-26-15) |
| Pure ML-KEM in TLS (`MLKEM768` `0x0201`, `MLKEM1024` `0x0202`) | Only with a written reason, and not yet an RFC | draft-ietf-tls-mlkem-11 (RFC Editor queue, Informational, Recommended N) |
| SSH `curve25519-sha256` / ECDH | **`mlkem768x25519-sha256`** | RFC 10042 §2.3.3 (IANA: SHOULD). Default in OpenSSH 10.0. `sntrup761x25519-sha512` (RFC 9941) is also acceptable, but it is not a NIST algorithm. |
| HPKE with DHKEM | Track draft-ietf-hpke-pq; it is not final. X-Wing can't be FIPS-validated yet (IG D.S). | draft-ietf-hpke-pq-05; draft-connolly-cfrg-xwing-kem-11 |

These stacks turn the hybrid on by default:
- OpenSSL 3.5.0
- Go 1.24 (`GODEBUG=tlsmlkem=0` turns it off)
- JDK 27 (JEP 527)
- BoringSSL (commit `e748facb`)
- Chrome 131
- Firefox 132

Sources are in `sources.md`.

Size check: the ClientHello grows by at least 1,184 bytes. Test proxies, load balancers and anything that assumes the ClientHello fits in one packet.

## 3. Signatures, certificates and PKI

| Today | Change to | Source |
| --- | --- | --- |
| ECDSA, RSA, EdDSA (any strength) | **ML-DSA-44 / 65 / 87** (Category 2 / 3 / 5) | FIPS 204. Categories: IR 8547 Table 3. Classical signatures are deprecated after 2030 and disallowed after 2035 (IR 8547 §4.1.1, Table 2). |
| Long-lived roots and trust anchors where you want hash-only assumptions | **SLH-DSA** (12 sets, `SLH-DSA-{SHA2,SHAKE}-{128,192,256}{s,f}`) | FIPS 205 §11, Table 2 |
| A transition period that needs both | **Composite ML-DSA** (one key and one signature, classical + ML-DSA), or dual signatures | RFC 10073. Dual signatures are allowed when one component is approved (IR 8547 §3.2.2). |
| X.509 certificates | ML-DSA (RFC 9881), SLH-DSA (RFC 9909) and ML-KEM (RFC 9935) algorithm identifiers | RFCs as listed |
| CMS / S/MIME | ML-DSA (RFC 9882), SLH-DSA (RFC 9814), ML-KEM (RFC 9936) | RFCs as listed |
| Public web certificates | Stay classical for now. ML-DSA in TLS is only draft-ietf-tls-mldsa-06 (code points `0x0904`–`0x0906`, Blocked in the RFC Editor queue). Move key exchange first. | draft-ietf-tls-mldsa |
| Private PKI (mTLS where you control both ends) | You may issue ML-DSA or composite certificates once every peer's stack supports RFC 9881 / 10073. Keep a classical chain in parallel until then. | RFC 9881, RFC 10073 |
| Short-lived tokens (JWT ES256), issuer = verifier | Change to HMAC (symmetric, and quantum-safe as is), or wait for a final JOSE/COSE ML-DSA spec | UNVERIFIED: JOSE/COSE ML-DSA status not checked here |

Sizes in bytes (FIPS 204 §4, Table 2):

| | private key | public key | signature |
| --- | --- | --- | --- |
| ML-DSA-44 | 2560 | 1312 | 2420 |
| ML-DSA-65 | 4032 | 1952 | 3309 |
| ML-DSA-87 | 4896 | 2592 | 4627 |

SLH-DSA-128s signatures are 7,856 bytes and 128f signatures are 17,088 (FIPS 205 Table 2).

Why signatures come second: "Unlike with encryption, where there is a threat of HNDL, an authentication system remains secure as long as the cryptographic algorithms and keys used to perform the authentication are secure when the authentication is performed" (IR 8547 §3.1.2). PQXDH §4.7–4.8 makes the same split between passive and active quantum attackers. The exceptions are verifiers you can't update after manufacture (IR 8547 §3.1.1) and trust anchors that outlive the deadline.

## 4. Code and firmware signing

| Today | Change to | Source |
| --- | --- | --- |
| ECDSA/RSA firmware or code signing, where the signer is an HSM you control | **LMS / HSS** (or XMSS) | SP 800-208. Key generation and signing only in a FIPS 140 Level 3+ hardware module (§8.1). The leaf index must be written to non-volatile storage before the signature is released, and every one-time key is used once (§8.1). Formats: RFC 8554 (LMS), RFC 8391 (XMSS); CMS: RFC 9708; X.509: RFC 9802. |
| Same, where state can't be managed safely (many signers, backups, VM snapshots) | **ML-DSA** or **SLH-DSA** (stateless) | FIPS 204 / 205 |
| A verifier in ROM that can't be updated | Ship, while the classical key is still safe, a second-stage loader signed classically that verifies everything after it with a PQ scheme. Write down the remaining risk: whoever can forge the ROM's algorithm can replace the second stage. Require PQ verification in ROM for all new hardware. | IR 8547 §3.1.1: when the verifier can't be updated, devices must "require quantum-resistant signatures" if they will still be in use once a quantum computer exists |
| Signed software packages (Sigstore) | Fulcio 1.10.1 has *experimental* ML-DSA certificates (RFC 9881); client tooling doesn't support them yet | Fulcio release notes (see `sources.md`) |

## 5. Data at rest

| Today | Change to | Source |
| --- | --- | --- |
| AES-128 / AES-192 / AES-256 | **Keep AES.** NIST does not require AES-256 for quantum resistance; AES-128 meets Category 1. Offer AES-256 (Category 5) as well; the user picks. A policy such as CNSA 2.0 fixes it at 256. | IR 8547 §4.1.3, Table 6; NIST PQC FAQ ("AES 128 will remain secure for decades to come") |
| 112-bit symmetric (for example 3-key TDEA) | Replace. It is disallowed in 2030. | IR 8547 §4.1.3 |
| Data keys wrapped with RSA-OAEP or ECIES | Wrap with a symmetric KEK in your KMS/HSM (AES key wrap, SP 800-38F), or with **ML-KEM + KDF** where a public-key wrap is needed | SP 800-38F; FIPS 203; SP 800-227 §4.3 |
| Ciphertext whose wrapped key could already have been copied | **Re-encrypt with new data keys.** Re-wrapping the old key does not help: the old RSA-wrapped copy still exists in backups and replicas. | Harvest-now-decrypt-later (HNDL): IR 8547 §1, §3 |
| GPG/OpenPGP with RSA/ECC | Symmetric encryption with a KMS-held key, or an OpenPGP PQC profile once one is final | UNVERIFIED: the OpenPGP PQC RFC status was not checked here |

## 6. Symmetric and hash primitives

| Today | Change to | Source |
| --- | --- | --- |
| SHA-256/384/512, SHA-3, SHAKE, HMAC, HKDF | **Keep** | IR 8547 §2.1.3: "NIST does not expect to need to transition away from these standards." |
| SHA-1 | Replace. Deprecated now, and disallowed in validated modules after 2030. | IR 8547 Table 8, note 4 |

## 7. Messaging apps (Signal-style)

Signal's specs are the reference here. Signal's code is the reference for its deployed choices. Neither is NIST-validated; see `testing.md`.

| Today | Change to | Source |
| --- | --- | --- |
| X3DH | **PQXDH**: add a signed last-resort PQ prekey plus signed one-time PQ prekeys, and run KEM encapsulation in the first message | PQXDH spec Rev 3 (2024-01-23) §2.5, §3.2–3.4 |
| The KEM choice | The spec leaves `pqkem` as a parameter, with CRYSTALS-Kyber-1024 given as an example (§2.1). Signal-Android generates `KEMKeyType.KYBER_1024` (`PreKeyUtil.java:191`), libsignal type byte `0x08`. libsignal also has `MLKEM1024 = 0x0A` behind a feature flag (`libsignal: rust/protocol/src/kem.rs` ~L204–226, GitHub `main`). **Kyber ≠ ML-KEM**: for a new build, use FIPS 203 ML-KEM-1024, and don't claim wire compatibility with Signal. | PQXDH §2.1; code as cited |
| X3DH KDF input | `KDF(DH1‖DH2‖DH3‖SS)`, or `KDF(DH1‖DH2‖DH3‖DH4‖SS)` with a one-time EC prekey. The KDF prefix F is 32 `0xFF` bytes for curve25519. | PQXDH §3.3, §2.2 |
| PQ prekey signatures | `Sig(IK, EncodeKEM(PQPK))`. The ranges of all encoding functions must be pairwise disjoint (a type byte). | PQXDH §2.1, §3.2 |
| Last-resort PQ prekey replay | Detect and reject replays of first messages | PQXDH §4.3 |
| KEM re-encapsulation attacks | Follow the spec's countermeasure | PQXDH §4.12 |
| Double Ratchet | **Triple Ratchet**: Double Ratchet + SPQR (ML-KEM-768 "Braid", chunked with erasure codes), message key `mk = KDF_HYBRID(ec_mk, pq_mk)`. Use Signal's crate; don't reimplement it. | Double Ratchet spec Rev 4 (2025-11-04) §5 (SPQR), §6 (Triple Ratchet), §6.5. ML-KEM-768 and the chunk counts (37 for the key, 34 for the ciphertext): Signal blog 2025-10-02. Crate: `signalapp/SparsePostQuantumRatchet` (AGPL-3.0). |
| Identity keys and signatures (XEdDSA) | Stay classical, and say so | PQXDH §4.1: "Authentication in PQXDH is not quantum-secure"; §4.8 |
| Unpadded message bodies | Append `0x80`, then zeros, to a multiple of **80 bytes** | `Signal-Android: lib/libsignal-service/.../internal/push/PushTransportDetails.java:15`; `Signal-iOS: SignalServiceKit/Util/Data+MessagePadding.swift:17-24` |
| Unpadded attachments | Pad to `max(541, floor(1.05^ceil(log(size)/log(1.05))))` | `Signal-Android: lib/libsignal-service/.../internal/crypto/PaddingInputStream.java:59` |
| Prekey rotation | Rotate the signed and last-resort keys every 2 days. A clock that moves backwards forces a rotation. | `Signal-Android: app/.../jobs/PreKeysSyncJob.kt:60, :94, :238, :251`; `Signal-iOS: .../PreKeyTaskManager.swift:61-64` |
| Prekey refill | After every PreKey message; when fewer than 10 one-time keys remain; batches of 100 | `MessageDecryptor.kt:146`; `PreKeysSyncJob.kt:55-56`; `PreKeyUtil.java:47`; `PreKeyTaskManager.swift:57-59, :316-320` |
| Old key cleanup | Signed and last-resort keys after 30 days, keeping the youngest. One-time keys after 90 days, keeping at least 200. | `PreKeyUtil.java:48, :222, :252, :265-266` |
| Archived sessions | At most 3. Unanswered sessions expire after 30 days. | `libsignal: rust/protocol/src/consts.rs` ~L11, ~L25; `Signal-iOS: .../PrekeyManagerImpl.swift:29` |
| Variable-bitrate call audio | CBR 32 kbps, 60 ms packets, DTX and FEC on | `ringrtc: src/rust/src/webrtc/media.rs:396-417` (default config) |
| Group sender keys | Their chains are symmetric, but the keys travel over 1:1 sessions. They are PQ only after those sessions are PQ, so rotate them once they are. Plaintext format changes break old members (`pitfalls.md` #25). | `pitfalls.md` #25 (no Signal `file:line` cited) |

## 8. When no hybrid option exists

Decide in this order, and write the decision down:

1. **Only a pure-PQ option exists, and you control both ends.** It is allowed: NIST approves ML-KEM and ML-DSA on their own, and IR 8547 §3.2 calls hybrids "temporary measures". Use it if the library is vetted and tested (`testing.md`). Record why classical was dropped.
2. **Only classical exists (a vendor, a protocol, an old device).**
   - Wrap the channel inside one that is PQ, for example a TLS tunnel with X25519MLKEM768.
   - Or mix a pre-shared symmetric key into the session key, if the protocol supports one.
   - Shorten the data's lifetime.
   - Put the item on the inventory with its IR 8547 date (deprecated after 2030, disallowed after 2035), and ask the vendor for a date.
3. **The peer can't be upgraded (fixed ROM, a partner's system).** Isolate it behind a gateway that speaks PQ on the other side. Record the remaining risk and its end date.
4. **Negotiation is not fallback.** TLS 1.3 and SSH pick the best group both sides offer, over an authenticated transcript (RFC 8446 §4.4). On a public endpoint, keep `X25519` after `X25519MLKEM768` so old clients still connect. On an internal endpoint where you control every client, offer only the hybrid.
5. **Never** add a silent fallback from PQ to classical in your own protocols. If a peer has ever advertised PQ, a classical-only handshake with it is a downgrade. Fail closed, and show a clear error (`pitfalls.md` #10, #24).

## Old patterns

<details>
<summary>Pre-standard names and code points: recognise them, don't ship them</summary>

- **Kyber / CRYSTALS-Kyber** is the round-3 submission, not FIPS 203 ML-KEM. Their bytes differ. Signal's deployed PQXDH still uses `KYBER_1024` (type `0x08`).
- **Dilithium** is not FIPS 204 ML-DSA. **SPHINCS+** is not FIPS 205 SLH-DSA.
- **Falcon / FN-DSA (FIPS 206)** has not been published. Don't plan on it.
- **TLS groups `0x6399` (X25519Kyber768Draft00) and `0x639A`** are draft code points. IANA now marks them "D" (RFC 10024 §7.4). Remove them.
- **IR 8547 initial public draft (Nov 2024)** has been replaced by the final (Oct 2026). Cite the final.

</details>
