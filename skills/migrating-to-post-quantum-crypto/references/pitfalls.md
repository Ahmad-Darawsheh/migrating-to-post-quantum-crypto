# Pitfalls

40 ways a PQC migration goes wrong, especially for messaging apps (PQXDH / Triple Ratchet) and their servers. Each entry gives the failure, then the rule.

## Contents

- Crypto and protocol (1–13)
- Key lifecycle (14–21)
- Rollout and compatibility (22–27)
- Size and transport (28–29)
- Supply chain, licences, hygiene (30–34)
- Process mistakes agents make (35–40)

Signal citations point to these checkouts:
- `Signal-Android` @ `b2b2860a48` (2026-01-14)
- `Signal-iOS` @ `4811eef519` (2026-05-13)
- `ringrtc` @ `2b923ec4`
- `libsignal` `main` on GitHub (approximate lines)

## Crypto and protocol

1. **Wrong parameter set in the docs.** The docs describe ML-KEM-768 (1,184-byte keys) while the code uses ML-KEM-1024 (1,568-byte keys and a 1,568-byte ciphertext, FIPS 203 §8, Table 3). A messaging app can legitimately use two sets at once, for example 1024 in the handshake and 768 in the ratchet.
   → Name the parameter set for every use. Assert exact lengths in code, tests and docs.
2. **A home-made port of the algorithm.** A pure-language ML-KEM written in-house passes its own round trips, but nothing proves it matches FIPS 203.
   → Never port the algorithm yourself. Wrap the best-assured library for the platform (`libraries.md` §1), and tell the user its tier.
3. **The native bridge (FFI).** A crash, a length mismatch or a leaked buffer at the language boundary breaks the crypto underneath.
   → The bridge catches panics, checks lengths on both sides, and wipes and frees every buffer. Zeroization is only best effort in garbage-collected languages and in stack copies; write that down.
4. **No type prefix on the PQ key signature.** A KEM prekey signed without a type byte stays safe only by luck of differing lengths. PQXDH §2.1 requires "the ranges of all encoding functions must be pairwise disjoint", and libsignal's `EncodeKEM` prefixes a type byte, `Kyber1024 = 0x08` (`libsignal: rust/protocol/src/kem.rs` ~L204–226).
   → Domain-separate every signed object.
5. **Verifying a signature modifies it.** For example, a verify routine clears the sign bit of the caller's signature or key.
   → Verify on copies. Never mutate inputs.
6. **Non-canonical encodings.** A non-canonical base key slips past a replay check. A server accepts non-canonical base64, or EC keys without their type byte.
   → Reject non-canonical points and encodings everywhere.
7. **Replays on the last-resort PQ key.** That key is reused by design (PQXDH §2.5, §4.3 "Replay and key reuse"), so first messages that use it can be replayed.
   → Keep a unique table of (pqKeyId, signedPreKeyId, baseKey) and reject repeats.
8. **A session-reuse shortcut skips the identity check.**
   → Check identity on every path that reuses a session.
9. **The server stores prekeys without verifying their signatures.**
   → The server verifies every signature (EC and PQ) on upload, off the network thread.
10. **Downgrade.** Bundles or messages without PQ data are still accepted. Reject them, and accept only the new protocol version. Pitfall 24 shows the cost for old clients.
11. **Overclaiming.** Identity signatures stay classical (XEdDSA), so the result is PQ confidentiality, not PQ authentication. PQXDH §4.1 says so: "Authentication in PQXDH is not quantum-secure." A home-grown PQXDH is also not Signal wire-compatible.
    → Say exactly which property became post-quantum.
12. **Key id 0 is accepted.**
    → Never create a key with id 0.
13. **One-time keys deleted at the wrong time.**
    → Delete one-time keys only after the MAC check, in the same transaction as the session.
    → Save the identity and commit the ratchet state only after the MAC check.

## Key lifecycle

14. **Old private keys are never deleted.**
    → Tie retention to the server's queue TTL.
    → Signal deletes signed and last-resort keys older than 30 days, keeping the youngest (`Signal-Android: app/.../crypto/PreKeyUtil.java:48, :222, :252`).
    → Signal deletes one-time EC and Kyber keys after 90 days, keeping at least 200 (`PreKeyUtil.java:265-266`).
15. **Keys rotate too rarely.** Signal rotates the signed and last-resort keys every 2 days (`Signal-Android: app/.../jobs/PreKeysSyncJob.kt:60, :238, :251`; `Signal-iOS: SignalServiceKit/Account/PreKeys/PreKeyTaskManager.swift:61-64`). A clock that moves backwards also forces a rotation (`< 0` at `PreKeysSyncJob.kt:94`).
16. **No refill after a first message.** One-time pools stay empty until the next scheduled sync. Signal syncs prekeys after every PreKey message (`Signal-Android: app/.../messages/MessageDecryptor.kt:146`) and refills below 10 keys (`PreKeysSyncJob.kt:55-56`; `PreKeyTaskManager.swift:57-59`).
17. **Key-upload retries and errors:**
    - a retry re-sends the same one-time keys
    - a timeout counts as a permanent failure
    - a "re-register" status never recovers
    - a failed sync waits days for its retry

    → A retry sends a fresh batch. Classify errors as temporary or permanent, and recover from a server request to re-register.
18. **Server write order and atomicity:**
    - a registration pairs an old identity with new keys
    - conditional and plain writes are mixed on the same row
    - the EC one-time key is taken before the PQ one, so it is wasted when the PQ take fails

    → Write the identity first. Take each one-time key atomically, and take the scarcer key first.
19. **Status codes.** A database or cache failure comes back with a status the client reads as "not registered", and the client never retries.
    → A temporary failure must never look like a permanent state.
20. **Too many archived sessions, and no expiry for unanswered ones.** libsignal keeps at most 3 archived sessions (`MAX_ARCHIVED_SESSIONS = 3`, `libsignal: rust/protocol/src/consts.rs` ~L11). It expires a session the other side never answered after 30 days (`MAX_UNACKNOWLEDGED_SESSION_AGE`, `consts.rs` ~L25; `Signal-iOS: SignalServiceKit/.../PrekeyManagerImpl.swift:29`).
21. **Public static test hooks can replace key generation or DH** for the whole app.
    → No swap points for crypto in production builds.

## Rollout and compatibility

22. **The server drops the old key-upload path,** so old apps can't register.
    → Ship the server change together with a server-enforced minimum app version.
23. **Messages queued across the upgrade.** Classical messages waiting in the queue can't be read after the upgrade.
    → Reject them before touching the session, and send a retry receipt so the sender re-sends over PQ.
    → Don't ask an old client for a resend it can only send classically. Record the server time of the first PQ upload and compare against it.
24. **A PQ-only client can't talk to old clients at all.** Users see "account no longer available", or a message that vanishes.
    → Decide the user-facing message as part of the rollout plan. Never fall back to classical silently: a fallback an attacker can trigger is a downgrade.
25. **Group sender keys created before the upgrade stay classical,** and so does an old member's ability to read them. Changing the plaintext format (adding padding, for example) breaks those members.
    → Ship format changes with the forced update.
26. **Database migrations on pre-release builds.** Devices that ran an unreleased PQ build can end up off the released migration path.
    → Plan a repair migration for them.
27. **Merging with a moving main branch.** Renamed config keys, or a merge that leaves a call to a deleted method in a forked protocol library.
    → Pin dependencies to exact commits, never to branch tips.

## Size and transport

28. **Uploads grow by an order of magnitude.** PQ prekey batches are large:
    - one oversized frame can stall a whole inbox
    - a lost reply leaves a setup screen hanging
    - group sends approach frame and codec limits

    → Recheck every size limit and timeout on the path.
29. **Ciphertext size leaks content type** (receipts, reactions, short texts).
    → Pad messages like Signal: append `0x80`, then zeros, to a multiple of 80 bytes (`Signal-Android: lib/libsignal-service/.../internal/push/PushTransportDetails.java:15`; `Signal-iOS: SignalServiceKit/Util/Data+MessagePadding.swift:17-24`). Verbose formats such as JSON may need a larger minimum size.
    → Pad attachments to Signal's buckets: `max(541, floor(1.05^ceil(log(size)/log(1.05))))` (`Signal-Android: lib/libsignal-service/.../internal/crypto/PaddingInputStream.java:59`). Put the real size inside the encrypted message.
    → Call audio leaks through variable bitrate. Signal's default encoder is constant bitrate: CBR on, 32 kbps, 60 ms packets, DTX and FEC on (`ringrtc: src/rust/src/webrtc/media.rs:396-417`).

## Supply chain, licences, hygiene

30. **A forked protocol library's main branch doesn't compile,** or its branch names and docs point the wrong way.
    → Pin the exact commit and verify that it builds.
31. **Licence.** libsignal and SPQR are AGPL-3.0.
    → Get a licence decision before release.
32. **Dependency conflicts** between the crypto library and the app.
    → Resolve them with an explicit, tested override.
33. **Logging:**
    - logging stays on in release builds
    - parse errors quote the decrypted text

    → Never log key material or plaintext. Check the release build.
34. **Skipping the audit.**
    → Book an independent cryptographic audit before release.

## Process mistakes agents make

35. **Stating Signal facts from memory.** Agents have claimed 160-byte padding blocks (the real block is 80), implemented Padmé, called something "same as Signal" when it wasn't, and written "as in Signal" in a diagram while the app lacked sealed sender.
    → Before claiming parity, cite the spec section or the reference repo's `file:line`.
36. **Wrong file references and stale docs.** A backlog item points at the wrong crypto file. Docs keep an old parameter set after the code changed.
    → Grep the code before writing a reference. Update the docs in the same change.
37. **Pointing a local test at shared infrastructure.** An env file connects the local server to a shared database, cache or storage.
    → Before starting anything, check where the hosts in an env file point. Read key names only; never print secrets.
38. **False test failures.** Tests fail only because a native library path isn't set.
    → Set up native libraries for tests. Compare any failures against the base branch before calling them regressions.
39. **A test whose setup can never happen.** For example, a size cap set below the file's own ciphertext.
    → Check that a test's setup is achievable before trusting a pass or a fail.
40. **Stopping at unit tests.** Measuring ciphertext on the wire or in the server queue is what proves padding works. Adversarial device rounds find what unit tests miss:
    - both sides sending the first message at once
    - re-ordered and duplicated delivery
    - a lost upload reply
    - empty one-time key pools
    - a tampered bundle
    - a burst of messages
