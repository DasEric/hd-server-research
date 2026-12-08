# 01 — Overview & Status

## The goal

Determine whether a **private, self-hosted Hay Day server** is feasible for the **1.74.99** client, for
personal game preservation. The reference point is the community tooling for the old client version.

## The upstream tooling (context, not included here)

The private-server ecosystem this research builds *context* on was created by **eliaswen**
(<https://github.com/eliaswen/hd-server>) and targets **Hay Day 1.43.150 / build 1598**. Three
components (described here only to explain the model; none of their code is in this repo):

- **hd-server** — the private server. Generates an X25519 key pair on first start, logs its public
  key, serves a bootstrap HTTP endpoint and the game TCP port.
- **hd-dumper** — extracts the runtime data tables from a Hay Day APK and scans `libg.so` for a
  data-type registry.
- **hd-patcher** — rewrites the Android client so it connects to a private server: it **replaces the
  embedded Supercell server public key with the private server's public key**, can bypass the
  private-IPv4 filter, rewrites the bootstrap URL, and neutralizes the 1598 ARM64 integrity checks,
  then produces a signed APK.

All three are **hard-locked to 1.43.150** (SHA-256 allow-lists, version-specific crypto round counts,
build-1598 offsets).

## The core problem — a 31-minor-version gap

| Component | Version |
|---|---|
| The client under study (Android + iOS) | **1.74.99** |
| The existing community server/patcher | **1.43.150 (build 1598)** |

Even a perfectly patched 1.74.99 client would not talk to a 1598 server: the protocol and the
version-specific crypto differ. Porting forward requires, at minimum:

1. Locating the **pinned server public key** in the 1.74.99 client (to substitute a private key).
2. Confirming the 1.74.99 **crypto round counts** and message framing.
3. Re-implementing the server side for 1.74.99.

Step 1 is the keystone — and it is where the 1.74.99 client's protections make things hard.

## High-level status (end of 2026-12-08)

- **Session crypto: mostly recovered.** Standard ChaCha confirmed bit-exact; the client uses
  **ChaCha8** for message streams (a ChaCha20 variant also exists); X25519 (NaCl/ref10) is present;
  three static per-message nonces were identified. The HChaCha subkey round count used in the key
  exchange was not re-measured. See [`02-protocol-and-crypto.md`](02-protocol-and-crypto.md).
- **Server public key: NOT located.** The 1598 key is confirmed **rotated** (absent from the decrypted
  image). The 1.74.99 key is reached only through obfuscated indirect dispatch and was not pinned down
  statically. See [`03-client-re.md`](03-client-re.md).
- **Protections: mapped in detail.** A professional multi-layer anti-tamper stack blocks the
  straightforward approaches. See [`04-protections.md`](04-protections.md).
- **Redistributable patching: blocked.** Re-signing the APK (even unmodified) self-destructs via a
  signature check; a DEX edit additionally trips a native integrity check. In-memory patching with
  plain root is possible on a rooted device but is not a redistributable artifact. See
  [`05-patching-feasibility.md`](05-patching-feasibility.md).

**Conclusion:** For 1.74.99, a working private server was **not achieved**. The blockers are
well-characterized (below). For the author, the pragmatic path forward is to continue on the
1.43.150 client, which the existing tooling already supports.

## Why document the dead ends

Most of the value here is negative results: *this* search returned nothing, *that* layer kills the
process, *this* approach cannot be redistributed. Those are expensive to rediscover, so they are
written down in detail for anyone attempting the same thing.
