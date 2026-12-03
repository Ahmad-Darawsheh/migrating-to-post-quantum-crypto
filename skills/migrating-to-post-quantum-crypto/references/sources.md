# Sources

Statuses were checked on 2026-12-03; library and platform rows on 2026-12-04. Drafts move, so re-check a status before you rely on it. Each entry gives a **status**. "Final" means a published standard. "Draft" means it can still change: don't cite a draft as if it were a standard.

## NIST: primitives and policy

| Document | Status | Link |
| --- | --- | --- |
| FIPS 203, ML-KEM | **Final**, 2024-08-13. Errata spreadsheet with no behaviour change (planning note 2025-11-17). | https://csrc.nist.gov/pubs/fips/203/final |
| FIPS 204, ML-DSA | **Final**, 2024-08-13. Errata 2026-07-31: signing loop limit 814 → 821. | https://csrc.nist.gov/pubs/fips/204/final |
| FIPS 205, SLH-DSA | **Final**, 2024-08-13 | https://csrc.nist.gov/pubs/fips/205/final |
| FIPS 206, FN-DSA (Falcon) | **Not published**, not even as a draft. NIST lists it as "in development". `/pubs/fips/206/ipd` returns 404. Don't plan on it. | https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization |
| SP 800-227, recommendations for KEMs | **Final**, September 2025 (the Jan 2025 draft is obsoleted) | https://csrc.nist.gov/pubs/sp/800/227/final |
| IR 8547, transition to PQC standards | **Final**, 2026-10-27. The Nov 2024 draft is obsoleted. The final keeps the dates (deprecated after 2030, disallowed after 2035), but now deprecates *all* strengths of RSA/ECC/EdDSA after 2030. It adds the ML-KEM-768 default, the EO 14412 / OMB M-26-15 deadlines and allows either combiner order, `Z‖T` or `T‖Z`, as long as the protocol fixes one (§3.2.1 and its footnote 1). | https://csrc.nist.gov/pubs/ir/8547/final, PDF https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf |
| SP 800-208, LMS/XMSS | **Final**, 2020-10-29 | https://csrc.nist.gov/pubs/sp/800/208/final |
| SP 800-186, curves | **Final**, Feb 2023 | https://doi.org/10.6028/NIST.SP.800-186 |
| FIPS 186-5, signatures (EdDSA approved) | **Final** | https://doi.org/10.6028/NIST.FIPS.186-5 |
| SP 800-56A Rev 3 | **Final** | https://doi.org/10.6028/NIST.SP.800-56Ar3 |
| FIPS 140-3 Implementation Guidance (C.K, D.S) | Living document, updated 2026-11-20 | https://csrc.nist.gov/csrc/media/Projects/cryptographic-module-validation-program/documents/fips%20140-3/FIPS%20140-3%20IG.pdf |
| HQC chosen as the backup KEM | News, 2025-03-11. No draft FIPS yet; the final standard is expected in 2027. | https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption |
| NIST PQC FAQ (AES-128 stays secure) | Web page | https://csrc.nist.gov/projects/post-quantum-cryptography/faqs |
| CAVP (no PQC vectors page; points to ACVP) | Program | https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program |
| ACVP-Server JSON vectors | Repo. Pin a commit. | https://github.com/usnistgov/ACVP-Server, docs https://pages.nist.gov/ACVP |
| CMVP (validated modules) | Program | https://csrc.nist.gov/projects/cryptographic-module-validation-program |

## IETF: wire formats

| Document | Status | Link |
| --- | --- | --- |
| TLS hybrid ECDHE-MLKEM (X25519MLKEM768 and others) | **RFC 10024**, Aug 2026 | https://www.rfc-editor.org/rfc/rfc10024 |
| TLS hybrid design | **RFC 9954** (Informational) | https://www.rfc-editor.org/rfc/rfc9954 |
| Pure ML-KEM in TLS | **Draft** (-11, RFC Editor queue) | https://datatracker.ietf.org/doc/draft-ietf-tls-mlkem/ |
| ML-DSA in TLS | **Draft** (-06, Blocked) | https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/ |
| ML-DSA in X.509 / CMS | **RFC 9881** / **RFC 9882** | https://www.rfc-editor.org/rfc/rfc9881, https://www.rfc-editor.org/rfc/rfc9882 |
| SLH-DSA in X.509 / CMS | **RFC 9909** / **RFC 9814** | https://www.rfc-editor.org/rfc/rfc9909, https://www.rfc-editor.org/rfc/rfc9814 |
| ML-KEM in X.509 / CMS | **RFC 9935** / **RFC 9936** | https://www.rfc-editor.org/rfc/rfc9935, https://www.rfc-editor.org/rfc/rfc9936 |
| Composite ML-DSA | **RFC 10073**, Nov 2026 | https://www.rfc-editor.org/rfc/rfc10073 |
| Composite ML-KEM | **Draft** (-23, RFC Editor queue) | https://datatracker.ietf.org/doc/draft-ietf-lamps-pq-composite-kem/ |
| SSH mlkem768x25519-sha256 | **RFC 10042** | https://www.rfc-editor.org/rfc/rfc10042 |
| SSH sntrup761x25519-sha512 | **RFC 9941** | https://www.rfc-editor.org/rfc/rfc9941 |
| HPKE PQ / X-Wing | **Drafts** | https://datatracker.ietf.org/doc/draft-ietf-hpke-pq/, https://datatracker.ietf.org/doc/draft-connolly-cfrg-xwing-kem/ |
| LMS / XMSS | RFC 8554 / RFC 8391 (Informational) | https://www.rfc-editor.org/rfc/rfc8554, https://www.rfc-editor.org/rfc/rfc8391 |
| IANA TLS Supported Groups | Registry | https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-parameters-8 |

## Stack defaults (vendor sources)

- OpenSSL 3.5: https://openssl-library.org/news/openssl-3.5-notes/
- Go 1.24: https://go.dev/doc/go1.24
- JDK 27, JEP 527: https://openjdk.org/jeps/527
- BoringSSL commit e748facb: https://github.com/google/boringssl/commit/e748facbaa5ef6e53aa51c68328e2b2245325e72
- Chrome 131: https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html
- Firefox: https://bugzilla.mozilla.org/show_bug.cgi?id=1919097
- OpenSSH: https://www.openssh.org/releasenotes.html
- Sigstore Fulcio: https://github.com/sigstore/fulcio/releases

## Signal: messaging protocols

| Document | Status | Link |
| --- | --- | --- |
| PQXDH specification | Revision 3, 2023-05-24, last updated 2024-01-23 | https://signal.org/docs/specifications/pqxdh/ |
| Double Ratchet specification (covers SPQR §5 and the Triple Ratchet §6) | Revision 4, 2025-11-04 | https://signal.org/docs/specifications/doubleratchet/ |
| X3DH specification (the classical original) | Revision 1 | https://signal.org/docs/specifications/x3dh/ |
| SPQR crate (AGPL-3.0) | Repo | https://github.com/signalapp/SparsePostQuantumRatchet |
| PQXDH announcement | Blog, 2023-09-19 | https://signal.org/blog/pqxdh/ |
| SPQR / Triple Ratchet announcement (ML-KEM-768; 37 and 34 chunks) | Blog, 2025-10-02 | https://signal.org/blog/spqr/ |
| libsignal (AGPL-3.0) | Repo | https://github.com/signalapp/libsignal |
| Message padding, old permalink | Code | https://github.com/signalapp/Signal-Android/blob/cdcb1de3d4c0a6c7ff7f80eed37b490743c311e5/libsignal/service/src/main/java/org/whispersystems/signalservice/internal/push/PushTransportDetails.java#L12-L57 |

### Checkouts used for `file:line` citations

Clone these at the listed commit to check a citation; line numbers move between commits.

| Repo | Commit | Pinned library |
| --- | --- | --- |
| [`Signal-Android`](https://github.com/signalapp/Signal-Android) | `b2b2860a48` (2026-01-14) | `libsignal-client = "0.86.11"` (`gradle/libs.versions.toml:29`) |
| [`Signal-iOS`](https://github.com/signalapp/Signal-iOS) | `4811eef519` (2026-05-13) | LibSignalClient pod 0.94.0 |
| [`ringrtc`](https://github.com/signalapp/ringrtc) | `2b923ec4` | |
| [`libsignal`](https://github.com/signalapp/libsignal) | cited at GitHub `main`, approximate lines. Pin a tag before relying on them. | |


## Other

- libcrux (formally verified ML-KEM, moved from cryspen/libcrux): https://github.com/celabshq/libcrux
- `phd-pqc-research` skill (a research-discipline workflow, not a migration guide). Useful rules from it:
  - "Historical names must not be assumed equivalent to final standardised versions": Kyber ≠ ML-KEM, Dilithium ≠ ML-DSA.
  - Separate final standards from drafts.
  - Mark unchecked claims UNVERIFIED instead of guessing.

  https://github.com/iamkristen/myskillset/blob/master/pqc-skill.md
- PQC Coalition (MITRE et al.), *PQC Migration Roadmap*, May 2025. Its four stages: Preparation → Baseline Understanding → Planning and Execution → Monitoring and Evaluation. The stage names come from press coverage; the PDF itself was behind a bot check and was not read. Check against IR 8547 final: the roadmap predates SP 800-227 final and IR 8547 final. https://pqcc.org/wp-content/uploads/2025/05/PQC-Migration-Roadmap-PQCC-2.pdf

## Libraries and platform APIs (checked 2026-12-04)

Per-library evidence, with links, is in `libraries.md` §3–5. The CMVP certificates cited there:

- OpenSSL FIPS Provider, cert #5586 (ML-KEM, ML-DSA, SLH-DSA): https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5586
- Go Cryptographic Module, cert #5581 (ML-KEM, ML-DSA): https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5581
- AWS-LC 3 Cryptographic Module, cert #5298 (ML-KEM, not ML-DSA): https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5298
- Modules in process (MIP list, algorithm scope not stated): https://csrc.nist.gov/projects/cryptographic-module-validation-program/modules-in-process/modules-in-process-list
