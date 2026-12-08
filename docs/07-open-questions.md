# 07 — Open Questions & Candidate Routes

What is still unsolved for a 1.74.99 private server, and the routes that remain plausible. This is a
research backlog, not a to-do list with payloads.

## The keystone (unsolved)

**Locate / redirect the pinned X25519 server public key** so the client performs ECDH with a private
server's key.

- Confirmed: the historic 1598 key is **rotated/absent**, and the key is **not an embedded constant in
  the networking library** — that library receives the key from its caller ([`03`](03-client-re.md)).
- Open: **where does the caller get it?** Candidate homes are `libg.so` (game/network glue) or
  `libapp.so` (Flutter/Dart AOT), or it is materialized at handshake time. This was not pinned down.

Candidate routes:

- **(A) Static — `libg.so` / `libapp.so`.** Dump and analyze the decrypted `libg.so` (and, harder, the
  Dart AOT in `libapp.so`) to find where the 32-byte peer key is produced and handed to the networking
  library. `libg.so` is large and may carry its own obfuscation; the Dart AOT is harder still.
- **(B) Dynamic capture at the ECDH.** Read the point argument at the Montgomery-ladder entry live
  during a handshake. Requires (1) an instrumentation channel that survives the native anti-frida, and
  (2) getting the client **past the splash to actually connect** — which did not happen under the one
  undetected channel that was available (the client stalled before networking). Both sub-problems are
  open.

## Secondary unknowns

- **HChaCha subkey round count** for 1.74.99 (the ChaCha stream count is solved: ChaCha8). Needed for a
  server port. See [`02`](02-protocol-and-crypto.md).
- **Message catalogue / login handshake** for 1.74.99 — types and framing across 31 minor versions.
- **The splash stall under instrumentation** — the client reached the splash and made zero `connect()`
  calls under the undetected gadget. Root cause unknown (early init / Supercell ID / license / raw
  syscalls / the gadget perturbing init). Diagnosing it is a prerequisite for any dynamic handshake
  capture.
- **Integrity-under-load for in-memory patching** — the root write channel is proven, but whether an
  actively-running self-CRC notices a *persistent* change to a CRC'd region was not tested (the process
  was frozen during the write test). See [`05`](05-patching-feasibility.md).

## The redistributability problem (separate from the keystone)

Even if the key were located and swapped in memory on a rooted device, that is **not** a form a
non-rooted user can install. A redistributable client needs a repackaged APK, which is blocked by the
signature + native-integrity layers ([`04`](04-protections.md), [`05`](05-patching-feasibility.md)).
Defeating those is effectively **defeating the packed native anti-tamper VM** — the single hardest
remaining problem, and the common blocker behind both the keystone and redistributability.

## Honest assessment

For 1.74.99, the realistic blockers form a chain where the **packed native anti-tamper VM** sits under
almost everything: it hides the key, self-CRCs the code, and kills instrumentation. Until that is
understood and neutralized (statically, or via an injection channel it does not detect), a 1.74.99
private server — and especially a *redistributable* patched client — is not reachable by the
approaches tried here.

The lower-effort alternative (outside this research) is to target the **1.43.150** client, which the
existing community tooling already supports end-to-end.
