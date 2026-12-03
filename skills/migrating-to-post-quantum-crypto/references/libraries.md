# Choosing and using a post-quantum library

The agent writes the migration code. It never writes ML-KEM, ML-DSA or SLH-DSA itself. It takes them from a library, picked by the order below, and **tells the user how much assurance each pick has**.

Checked on 2026-12-04. Certificates, versions and platform APIs change often, so re-check a row before you rely on it.

## Contents

1. The order to pick from
2. What to tell the user
3. Libraries and their evidence
4. Platform routes (iOS, Android, JVM, .NET, Go, Node, browser, Python, Rust)
5. Flutter and Dart
6. Writing the code around a library

## 1. The order to pick from

For each platform, take the highest tier available:

| Tier | What counts | Examples (§3) |
| --- | --- | --- |
| **A. Validated** | A FIPS 140-3 module whose CMVP certificate lists the algorithm. Use the module version named for that certificate. | OpenSSL FIPS provider (cert #5586), Go Cryptographic Module (#5581), AWS-LC 3 (#5298, ML-KEM only) |
| **B. Platform crypto** | The OS or language runtime's own API, maintained and patched by the vendor | Apple CryptoKit, JDK 24+, .NET 10, Go `crypto/mlkem`, Node.js 24.7+ |
| **C. Verified or audited** | A library with formal proofs or an independent audit of the code you ship | mlkem-native, mldsa-native, libcrux (partly verified, pre-release) |
| **D. Maintained, unaudited** | Maintained, passes NIST vectors, but no audit or proof | RustCrypto `ml-kem`, noble-post-quantum, Bouncy Castle `bcprov`, pure-Dart packages |
| **Never in production** | Your own port; a library that says it is not for production, retired or deprecated | home-made code, liboqs, PQClean, pqm4 |

Rules:
- **FIPS required?** Only tier A counts, and only inside the module's validated configuration.
- **A tier-D pick is allowed, but say so.** Use it when nothing higher exists on that platform or when the user asks for it. Tell the user (§2) and record it in report sections 2 and 6.
- **The user may prefer a lower tier**, for example pure Dart for one codebase. That is their call. Record the choice and what it gives up.
- **A wrapper is code you ship too.** A package that wraps a tier-A–C core inherits the core's tier only for the core. Review the wrapper, check which core version it vendors, and run the NIST vectors through the wrapper.
- **Every pick runs the ACVP vectors** (`testing.md`), whatever its tier. A tier is evidence about the code; vectors prove your build and your bindings.

## 2. What to tell the user

Do this whenever a pick is below tier B, or when the routes differ in tier (as in Flutter). Ask it in the same round as the security levels (`choosing-security-levels.md` §2): recommendation first, then the alternatives. Don't block on it. If the user is away, build the highest-tier route, say so at the top of your message, and record it as the agent's pick in report section 2.

Each option states:
- the library and its exact version
- its tier and evidence (certificate number, proof, audit, or "none")
- what is missing, such as "no independent audit" or "no constant-time claim"
- the effort, such as "needs a Swift plugin" or "needs a Rust toolchain"

Example:

> **ML-KEM on Android** (Android has no OS API for ML-KEM, §4)
>
> 1. **mlkem-native through `dart:ffi` (Recommended).** Tier C: CBMC proofs for the C code, HOL-Light proofs for the assembly. Needs a C build in the plugin.
> 2. `pqcrypto` 0.4.5, pure Dart. Tier D: passes NIST vectors, no audit, no FIPS claim. Easiest to add.

## 3. Libraries and their evidence

| Library | Algorithms | Tier and evidence | Source |
| --- | --- | --- | --- |
| OpenSSL 3.5+ | ML-KEM, ML-DSA, SLH-DSA; X25519MLKEM768 in TLS | **A**: FIPS provider, CMVP cert #5586 (Active, ML-KEM, ML-DSA, SLH-DSA listed). openssl-library.org names provider 3.5.9 as the validated version. | csrc.nist.gov CMVP certificate 5586; https://openssl-library.org/source/ |
| Go | `crypto/mlkem` (1.24), `crypto/hpke` X-Wing (1.26), `crypto/mldsa` (1.27) | **A**: Go Cryptographic Module, cert #5581 (ML-KEM and ML-DSA) and #5247 (ML-KEM). Also B. | CMVP certificates 5581, 5247; https://go.dev/doc/security/fips140 |
| AWS-LC / aws-lc-rs | ML-KEM, ML-DSA, hybrid TLS groups | **A for ML-KEM only**: "AWS-LC 3 Cryptographic Module", certs #5298 and #5314 list ML-KEM and not ML-DSA. AWS-LC 5 is in review. Its ML-KEM is mlkem-native. **aws-lc-rs:** its README maps FIPS module 3.0.x to aws-lc-rs below 1.18.0 and module 4.x to the latest, which is still in process. So aws-lc-rs 1.18+ is tier C, not A. | CMVP certificate 5298; https://github.com/aws/aws-lc/blob/main/crypto/fipsmodule/FIPS.md |
| BoringSSL | `mlkem.h`, `mldsa.h`, `slhdsa.h`, `xwing.h` | **C/D**: its own FIPS.md says "BoringSSL as a whole is not FIPS validated". The PQ module is in review. Not exposed to Android apps. | https://boringssl.googlesource.com/boringssl/+/HEAD/crypto/fipsmodule/FIPS.md |
| mlkem-native, mldsa-native | ML-KEM; ML-DSA | **C**: CBMC proofs of memory and type safety for the C code; HOL-Light proofs of correctness and constant time for the AArch64/x86_64 assembly. v2.1.0. | https://github.com/pq-code-package/mlkem-native; https://github.com/pq-code-package/mldsa-native |
| libcrux (`libcrux-ml-kem`, `-ml-dsa`) | ML-KEM, ML-DSA, X-Wing | **C, partly**: ML-KEM portable and AVX2 code verified with hax and F\*; ML-DSA only in part. Pre-release (0.0.12). The extracted C code does not zeroize yet. | https://github.com/celabshq/libcrux |
| Apple CryptoKit / corecrypto | ML-KEM-768/1024, ML-DSA-65/87, X-Wing | **B**. The OS 26 corecrypto module is in CMVP review; no active corecrypto certificate lists ML-KEM yet. | https://developer.apple.com/documentation/cryptokit/xwingmlkem768x25519 |
| SymCrypt | ML-KEM, ML-DSA, LMS, XMSS | **B** on Windows. Cert #5313 lists no ML-KEM or ML-DSA. | https://github.com/microsoft/SymCrypt/blob/main/CHANGELOG.md |
| Bouncy Castle Java `bcprov` 1.79+ | ML-KEM, ML-DSA, SLH-DSA | **D**. The validated BC-FJA module (cert #4943) does not list them. | https://www.bouncycastle.org/resources/latest-nist-pqc-standards-and-more-bouncy-castle-java-1-79/ |
| RustCrypto `ml-kem`, `ml-dsa`, `slh-dsa`, `x-wing` | as named | **D**: the README says it "has never been independently audited". | https://github.com/RustCrypto/KEMs |
| noble-post-quantum (JS) 0.7.1 | ML-KEM, ML-DSA, SLH-DSA, X-Wing | **D**: "has not been independently audited yet"; self-audited at 0.6.1. | https://github.com/paulmillr/noble-post-quantum |
| liboqs | ML-KEM, ML-DSA, SLH-DSA | **Never in production**: its README says not to rely on it in production. Fine for prototypes and interop tests. | https://github.com/open-quantum-safe/liboqs |
| PQClean, pqm4 | various | **Never**: PQClean is archived; pqm4 is deprecated. Use mlkem-native or mldsa-native instead. | https://github.com/PQClean/PQClean; https://github.com/mupq/pqm4 |

## 4. Platform routes

| Platform | Best route | Notes and source |
| --- | --- | --- |
| iOS / macOS 26+ | CryptoKit: `MLKEM768`, `MLKEM1024`, `MLDSA65`, `MLDSA87`, `XWingMLKEM768X25519`, HPKE suite `XWingMLKEM768X25519_SHA256_AES_GCM_256`; Secure Enclave variants for ML-KEM and ML-DSA | Secure Enclave keys can't be `OneTimePrivateKey`. Below iOS 26, use a tier-C library through FFI. https://developer.apple.com/tutorials/data/documentation/cryptokit/enhancing-your-app-s-privacy-and-security-with-quantum-secure-workflows.md |
| Android | **No OS API for ML-KEM.** Android 17 (API 37) adds ML-DSA-65/87 in Keystore, on devices with KeyMint 5+. `android.crypto.hpke` only implements X25519. BoringSSL is not exposed to apps through the NDK. | Ship a library: mlkem-native or aws-lc-rs through JNI/FFI (tier C/A), or Bouncy Castle (D). https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec; https://boringssl.googlesource.com/boringssl/+/main/PORTING.md |
| JVM server | JDK 24+: `KEM.getInstance("ML-KEM")` (JEP 496), `Signature.getInstance("ML-DSA")` (JEP 497) | B. https://openjdk.org/jeps/496; https://openjdk.org/jeps/497 |
| .NET 10 | `MLKem`, `MLDsa`, `SlhDsa`, `CompositeMLDsa` | Needs OpenSSL 3.5+ or Windows CNG with PQC. `MLDsa` and `SlhDsa` are marked experimental (`SYSLIB5006`). macOS not listed. https://learn.microsoft.com/dotnet/core/whats-new/dotnet-10/libraries |
| Go | `crypto/mlkem`, `crypto/mldsa` (1.27), FIPS mode via the Go Cryptographic Module | A/B. https://go.dev/doc/security/fips140 |
| Node.js | `crypto.encapsulate` / `decapsulate` with `'ml-kem-768'` (24.7.0+), ML-DSA (24.6.0+), SLH-DSA (24.8.0+) | Needs Node built with OpenSSL 3.5+. https://nodejs.org/api/crypto.html |
| Browser | **No browser ships WebCrypto ML-KEM on by default.** Chrome has a flag (`webcrypto-pqc`); Firefox 157 has it behind a pref; the spec is a WICG draft. | Use WASM of a tier-C library, or noble-post-quantum (D). https://wicg.github.io/webcrypto-modern-algos/ |
| Python | pyca/cryptography 48.0.0+: `MLKEM768PrivateKey`, `MLKEM1024PrivateKey`, ML-DSA | The wheels use OpenSSL 3.5. https://github.com/pyca/cryptography/blob/main/CHANGELOG.rst |
| Rust | `aws-lc-rs` 1.19 (`kem::ML_KEM_768`, optional `fips` feature), `libcrux-ml-kem`, RustCrypto `ml-kem` | C/D as in §3. aws-lc-rs is tier A only on a version whose FIPS module is on a certificate (below 1.18.0 for module 3.x). https://github.com/aws/aws-lc-rs |
| C / embedded | mlkem-native, mldsa-native (portable C plus native backends) | C. Memory and stack limits on small microcontrollers are not covered here: mark them `UNVERIFIED` and measure. |

## 5. Flutter and Dart

Dart has no ML-KEM in its SDK, and the `cryptography` / `cryptography_flutter` packages have none either. There are three routes. Tell the user about all three; they can pick a different one from your recommendation.

| Route | How | Tier | Cost |
| --- | --- | --- | --- |
| **1. Platform channel to the OS** | A small Swift plugin calling CryptoKit (iOS/macOS 26+), reached through a platform channel or Pigeon | B, Apple's own code | No pub.dev plugin wraps CryptoKit's ML-KEM yet, so you write one. **Android has no OS ML-KEM**, so Android needs route 2 or 3. Not for web. |
| **2. FFI to a vetted native library** | `dart:ffi` with build hooks (Dart 3.10+; Flutter 3.38+ `package_ffi` template) to mlkem-native / mldsa-native, or `flutter_rust_bridge` 2.13 to `aws-lc-rs` or `libcrux` | C (A only for an aws-lc-rs version whose FIPS module is certified, §3) | One core on every platform. `flutter_rust_bridge` targets web (WASM), but whether a given core builds for `wasm32` is `UNVERIFIED` here: build it before you promise it. Needs a C or Rust toolchain in CI. |
| **3. Pure Dart package** | `pqcrypto` 0.4.5 (verified publisher yardenah.com; ML-KEM, ML-DSA, SLH-DSA; NIST vectors; "No algorithm in this package claims CMVP/FIPS 140 module validation"), `post_quantum_crypto` 2.3.1 ("No independent security review has been performed yet") | D | Easiest, works on web. No audit, and no package claims to resist timing side channels. |

Existing FFI wrappers are tier D as wrappers, even when their core is tier C: `tom_pqc` 0.1.2 (mlkem-native and mldsa-native v2.0.0, unverified publisher, no web), `mlkem_native` 1.1.0, `darkbio_crypto` 0.21.4 (Rust via flutter_rust_bridge), `liboqs` / `oqs` (liboqs: never in production). Sources: each package's pub.dev page, checked 2026-12-04.

**How to recommend:**
- Recommend the highest tier per platform, even if that means two backends. Don't trade a tier for a single code path yourself; offer that trade-off as an option.
- iOS: route 1 on iOS 26+, route 2 below it (ask the minimum iOS version). Android: route 2.
- One code path everywhere, including web: route 2 through `flutter_rust_bridge`, if the core builds for WASM. If it doesn't, the web build needs route 3 or noble-post-quantum (tier D), and the user should hear that.
- The user wants pure Dart: route 3 is fine. Say what it gives up, record it, and test it like any other backend.

Different routes on different platforms mean different implementations. Run the ACVP vectors on each backend (on device or simulator), and test interop between every pair: iOS ↔ Android ↔ web.

## 6. Writing the code around a library

- **One interface,** for example `Kem` with `generate`, `encapsulate` and `decapsulate`, plus a `Signer`. App code never imports the library directly. Each backend is one implementation, chosen per platform. That is also your algorithm agility.
- **Pin the exact version or commit** in the lockfile and in the report. For FIPS, pin the version on the certificate.
- **Check lengths at the boundary** (FIPS 203 §7.2 and §7.3; `testing.md` §2) before bytes cross FFI or a platform channel. Map native errors to the app's own error type and never swallow them. Decapsulating a bad ciphertext returns a key, not an error (implicit rejection).
- **Agree on key formats across backends:** seed or expanded decapsulation key (FIPS 203 §3.3). Check which form each backend imports and exports.
- **Keys:** use the platform key store where it supports the algorithm (Secure Enclave for ML-KEM on Apple; Android Keystore only for ML-DSA on Android 17+). Elsewhere, encrypt them at rest under a key-store key. Wipe buffers where the language allows; Dart and the JVM can't promise it, so write that down. Never log keys.
- **Bridges are code you ship:** catch panics on the native side, free every buffer, and keep secret-dependent branches out of the glue.
- **Re-check tiers at each release:** certificates expire, modules enter review, and libraries leave pre-release.
