# Per-project checklist

Copy this into the project, for example `docs/pqc-migration.md`, and fill it in. An item is done only when its evidence column has a link, a commit, or a test name.

## A. Inventory

| # | Where (file / service / device) | Today's algorithm and size | Protects (confidentiality / authentication / integrity) | How long it must stay secret or trusted | Who controls each end | Library and version |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | | | | | | |

Search the code and config for:
- `RSA`, `EC`, `ECDH`, `X25519`, `Ed25519`, `ECDSA`, `secp256r1`, `P-256`, `DH`
- `KeyPairGenerator`, `KeyAgreement`, `Signature.getInstance`, `EVP_PKEY`, `CryptoKit`, `crypto/ecdh`, `libsodium`, `jose`, `jwt`, `alg`
- TLS group and cipher lists, certificate pinning, HSM/KMS key specs
- stored blobs that hold wrapped keys
- firmware and boot verifiers

## B. Decisions

- [ ] For every row: the target from `references/mapping.md`, its parameter set, and the source (spec section or `file:line`). Write `UNVERIFIED` where you have none.
- [ ] **The user chose** every security level where more than one option is approved (`references/choosing-security-levels.md`). The options offered and the answer are recorded.
- [ ] Key establishment is hybrid. Any pure-PQ or classical-only item has a written reason (`references/mapping.md` §8).
- [ ] Order follows harvest-now-decrypt-later:
  1. key establishment and long-lived encrypted data
  2. verifiers that can't be updated, and long-lived roots
  3. other signatures
  4. short-lived tokens
- [ ] FIPS mode needed? If so, note which groups are allowed (`references/mapping.md` §1–2) and which modules have CMVP certificates.
- [ ] Every algorithm name is the final one: ML-KEM, not Kyber; ML-DSA, not Dilithium. Anything that is still a draft is marked as one.

## C. Build

- [ ] For each platform, the highest-tier library available (`references/libraries.md` §1), pinned to an exact version or commit, that builds from clean. No own ports, and no crypto swap-points in production builds.
- [ ] The user was told each pick's tier and evidence; any unaudited pick, and the routes not taken, are recorded in the report.
- [ ] One interface over the library; each platform backend is one implementation behind it.
- [ ] Algorithm IDs and versions are in every stored blob and on the wire.
- [ ] Every size limit on the path has been re-checked: DB columns, frames, codecs, headers, cookies, QR codes, push payloads, MTU, timeouts.
- [ ] Every signed object is domain-separated. Encodings are canonical. Verification never mutates its inputs.
- [ ] Secrets are wiped where the language allows it, and the limits are written down.
- [ ] No key material or plaintext appears in logs, checked on a release build.

## D. Test (`references/testing.md`)

- [ ] ACVP vectors pass for every shipped parameter set: keyGen, encaps/decaps or sigGen/sigVer, both `-tr1` and the base revision. The ACVP-Server commit is recorded.
- [ ] FIPS 203 §7.2 and §7.3 checks are tested with failing inputs, and implicit rejection is tested.
- [ ] ACVP vectors run on every backend (each platform, on device or simulator), not only on one.
- [ ] Interop with an independent implementation in both directions, and between every pair of your own backends; seed and expanded key formats agree.
- [ ] Combiner output is pinned by a test (order, FixedInfo).
- [ ] The FIPS 204 errata loop limit (821) is checked, if you sign.
- [ ] Wire and queue measurements; adversarial rounds:
  - both sides start at once
  - reorder and duplicate messages
  - lost reply
  - empty key pools
  - tampered bundle or certificate
  - burst sends

## E. Rollout

- [ ] The server or backend ships first, with capability flags and a server-enforced minimum client version.
- [ ] **The user chose** the old-client policy (hard cut / window until a date / keep where negotiation is safe), what old users see, and how queued data is handled (`references/choosing-security-levels.md` §7).
- [ ] Old clients get that user-visible behaviour. There is no silent classical fallback once a peer has advertised PQ.
- [ ] Data queued or stored across the upgrade is handled: re-sent over PQ, or re-encrypted with new keys.
- [ ] Key retention is tied to the queue TTL, and rotation and refill are scheduled.
- [ ] Licences are cleared (libsignal and SPQR are AGPL-3.0).

## F. Claims and sign-off

- [ ] Write the claim as: "Post-quantum: confidentiality of X. Still classical: authentication of Y. Not NIST-validated: protocols Z."
- [ ] No "same as Signal" claim without a spec section or `file:line` for each item.
- [ ] `docs/pqc-migration-report.md` is written from `assets/migration-report-template.md`, passes the check loop in `SKILL.md`, and is committed.
- [ ] An independent cryptographic audit is booked or done.
- [ ] Review dates are set: IR 8547 (deprecated after 2030, disallowed after 2035), FIPS 206, the HQC FIPS, and the drafts you depend on.
