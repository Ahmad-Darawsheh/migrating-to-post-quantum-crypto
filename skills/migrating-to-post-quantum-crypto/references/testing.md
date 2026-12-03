# Testing against NIST

Round-trip tests only show that the code agrees with itself. A wrong NTT constant, a round-3 Kyber hash, a missing implicit rejection, or a wrong byte order still round-trips perfectly. NIST's known-answer vectors catch those bugs. Run them on every build, for **every parameter set you ship**.

## 1. Where the vectors are

- **CAVP** (https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program) has no PQC sample-vector page. It points to ACVTS and https://pages.nist.gov/ACVP.
- **ACVP-Server** (https://github.com/usnistgov/ACVP-Server), folder `gen-val/json-files/`, is the source. Pin the commit you test against.
- Each folder has `prompt.json` (the inputs), `expectedResults.json` (the answers), and `internalProjection.json` (both). `registration.json` and `validation.json` are also there.
  - Watch for one quirk: `SLH-DSA-keyGen-FIPS205-tr1` capitalises `InternalProjection.json`.
- `-tr1` folders are a newer test revision of the same standard. For ML-KEM, tr1 adds `keyFormats: ["seed","expanded"]`. Run both revisions.
- Filter `testGroups` by `parameterSet` (for example `ML-KEM-768`). Fail the test run if a parameter set you ship has no group.

| Primitive | ACVP folders | What they cover |
| --- | --- | --- |
| ML-KEM (FIPS 203) | `ML-KEM-keyGen-FIPS203`; `ML-KEM-encapDecap-FIPS203`; `ML-KEM-encapDecap-FIPS203-tr1` | keyGen from `(d, z)` (Alg. 16); `encapsulation` from `(ek, m)` (Alg. 17); `decapsulation` (Alg. 18, including implicit rejection); **`encapsulationKeyCheck`** and **`decapsulationKeyCheck`** groups (10 tests per parameter set) |
| ML-DSA (FIPS 204) | `ML-DSA-keyGen-FIPS204`; `ML-DSA-sigGen-FIPS204`; `ML-DSA-sigGen-FIPS204-tr1`; `ML-DSA-sigVer-FIPS204` | keyGen from the seed; signing (deterministic and hedged, FIPS 204 §3.4 and Alg. 2 line 5); verification, including invalid signatures |
| SLH-DSA (FIPS 205) | `SLH-DSA-{keyGen,sigGen,sigVer}-FIPS205`, each with `-tr1` | all 12 sets |
| LMS (SP 800-208) | `LMS-keyGen-1.0`, `LMS-sigGen-SP800-208`, `LMS-sigVer-SP800-208` | ACVP has no XMSS folder, so test XMSS against RFC 8391's own material and an independent implementation |
| X25519 / X448 | `XECDH-keyGen-RFC7748`, `XECDH-keyVer-RFC7748`, `XECDH-SSC-RFC7748` | the classical half of a hybrid |
| X-Wing | `X-WING-keyGen-1.0`, `X-WING-encapDecap-1.0` | only if you use it. It can't be FIPS-validated yet (IG D.S). |
| Classical ECDH half (P-256 / P-384) | `KAS-ECC-SSC-Sp800-56Ar3` | the shared-secret computation |
| Combiner KDF | `KDA-OneStep-Sp800-56Cr2`, `KDA-TwoStep-Sp800-56Cr2`, `KDA-HKDF-Sp800-56Cr2` | the KDF inside your hybrid combiner |

## 2. ML-KEM input checks (FIPS 203 §7.2, §7.3)

Test each check with inputs that must **fail**:

| Check | Rule | Test input |
| --- | --- | --- |
| Encapsulation key type check (§7.2, step 1) | `len(ek) == 384k + 32`, which is 800 / 1184 / 1568 bytes | ek one byte short and one byte long → rejected |
| Modulus check (§7.2, step 2, eq. 7.1) | `ByteEncode12(ByteDecode12(ek[0:384k])) == ek[0:384k]`: every coefficient is below q = 3329 | ek with one coefficient set to 3329 or more → rejected (ACVP `encapsulationKeyCheck` has such cases) |
| Ciphertext type check (§7.3, step 1) | `len(c) == 32(d_u·k + d_v)`, which is 768 / 1088 / 1568 bytes. This check **"shall be performed with every execution"**. | truncated or extended c → rejected |
| Decapsulation key type check (§7.3, step 2) | `len(dk) == 768k + 96`, which is 1632 / 2400 / 3168 bytes | wrong-length dk → rejected |
| Hash check (§7.3, step 3, eq. 7.2) | `H(dk[384k : 768k+32]) == dk[768k+32 : 768k+64]` | dk with one bit flipped in the embedded ek → rejected |
| Implicit rejection (§6.3, Alg. 18) | a well-formed but wrong c returns `J(z‖c)`, never an error and never the real K | flip each byte region of c → output differs from K, has the same length, and raises no exception |

You may skip the key checks only when the module generated or already checked that key itself, or a trusted party vouches for it, and the key is stored so it can't be changed (FIPS 203 §7.2–7.3; SP 800-227 §3.2). The ciphertext check is never skipped.

Sizes to assert (FIPS 203 Table 3; FIPS 204 Table 2) are in `mapping.md`. Assert them in code, in tests and in docs (`pitfalls.md` #1).

## 3. Errata that affect tests

- **FIPS 204 (errata row dated 2026-07-31; §4, App. C):** the minimum loop limit for internal signing rises from **814 to 821** (Table 3). An implementation that hard-caps signing iterations at 814 can fail valid signings. Check yours.
- **FIPS 203 (rows dated 2025-03-31 and 2025-10-17):** a comment fix in Alg. 15 and a clarification in Appendix A. Neither changes behaviour.
- The errata spreadsheets are linked from each FIPS page under "Documentation". Re-check them before release.

## 4. Beyond NIST vectors (required, but not NIST)

- **Interop with an independent implementation, both directions.** For example, Go `crypto/mlkem`, libcrux, BoringSSL or AWS-LC against yours. Agree on the key format: FIPS 203 §3.3 lets you store the 64-byte seed `(d, z)` instead of the expanded dk. Test seed → expanded agreement.
- **Randomness:** inject a deterministic RNG so ACVP keyGen and encaps outputs match byte for byte. In production builds, the only source is the platform CSPRNG.
- **Constant time:** no secret-dependent branches, table lookups or divisions. Review this by hand and run a timing test on decaps.
- **Hybrid combiner:** feed fixed K1, K2, c1, c2, ek1 and ek2, and assert the output bytes, so the order and FixedInfo are locked (SP 800-227 §4.6). For TLS, test the byte order of the shares (RFC 10024 §4.1: ML-KEM first in X25519MLKEM768). Also test a client that *lists* the hybrid but sends only an X25519 key share. Record whether your server asks for the hybrid (HelloRetryRequest) or accepts the classical share. That depends on the stack, so measure it; don't assume.
- **Supplementary vector sets** (Wycheproof, C2SP CCTV) are useful, but they are not NIST. Check their file names when you pin them; don't cite them from memory.
- **Wire-level checks:** measure ciphertext on the wire or in the server queue. Padding and size claims are proven there, not in unit tests (`pitfalls.md` #40).

## 5. What NIST can't validate

| Part | Status | Source | How to test it instead |
| --- | --- | --- | --- |
| PQXDH, Triple Ratchet, SPQR, sealed sender, padding | Protocols, not primitives. There is no NIST validation for them. | NIST validates algorithms (CAVP) and modules (CMVP), not app protocols | Signal's specs; interop with libsignal or the SPQR crate where licences allow; adversarial device rounds (`pitfalls.md` #40); an independent audit |
| X25519 | **Not approved** in FIPS mode | IG C.K Resolution 5; SP 800-186 §3.1.4, Table 2 (Curve25519 is an "alternative representation"); SP 800-56A Rev 3 App. D (not listed) | ACVP `XECDH-*-RFC7748` folders. In a hybrid it counts as "no security claimed" (IG D.S Scenario 2). |
| Ed25519 | **Approved** | FIPS 186-5 §7 | ACVP `EDDSA-KeyGen-1.0`, `EDDSA-SigGen-1.0`, `EDDSA-SigVer-1.0` |
| XEdDSA (Signal identity signatures) | **Not a NIST scheme.** FIPS 186-5 approves EdDSA, not XEdDSA. | FIPS 186-5 §7 | Signal's XEdDSA spec and libsignal interop |
| X-Wing | Can't be validated yet | IG D.S | its draft's vectors |
| A "validated" library | Only the **module and version** on its CMVP certificate | https://csrc.nist.gov/projects/cryptographic-module-validation-program | check the certificate number and the operating environment |

Say this in the report: "primitives tested against NIST ACVP vectors at commit X; protocols not NIST-validated; independent audit: pending or done".
