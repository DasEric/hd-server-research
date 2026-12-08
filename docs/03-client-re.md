# 03 — Client Structure & Native RE

How the 1.74.99 client is laid out, where the networking/crypto lives, and the state of the
server-key hunt. Addresses are given as **library-relative virtual addresses** (as RE findings); no
bytes are reproduced.

## Binaries (described, not included)

- **Android** (split APK / XAPK): a base package plus ABI/locale config splits and an install-time
  asset pack. `minSdk 32`, `targetSdk 36` (Android 14+), single process. Native libraries (arm64):
  - `libg.so` (~25 MB) — the game engine.
  - **`libsupercell_hayday.so` (~7 MB) — networking / crypto.** (New in this version.)
  - `libapp.so` + `libflutter.so` — Flutter (Supercell ID UI); `libscid_sdk.so`, `libfmod.so`, etc.
- **iOS**: a single arm64 Mach-O (`cryptid = 0`, i.e. already decrypted on the analyzed copy),
  bundle id `com.supercell.soil`.

## Structural change vs 1.43.150

The networking/crypto layer **moved out of `libg.so` into the new `libsupercell_hayday.so`.** The old
tooling targets `libg.so`, so its offsets and logic do not transfer.

## Code packing (why static searches failed)

The on-disk R-X (code) segment of `libsupercell_hayday.so` is **encrypted at rest**: several MB measure
entropy ~8.0 on disk. The library **self-decrypts into RAM at process start**, before any networking.
Consequently:

- The ChaCha call sites and the X25519 constants are **garbage/undefined on disk** but **clean code in
  a decrypted memory image** (entropy drops to normal code levels after decryption).
- Every static constant hunt over the *file* came up empty — the curve25519 `a24` constant
  (121665/121666), the X25519 scalar clamp, the ed25519 order L, and the historic 1598 server key are
  all **absent from the packed file**, while the order L and basepoint **do** appear once decrypted.

The practical consequence: meaningful static analysis of this library requires a **decrypted image**,
not the shipped file.

## Crypto located (in the decrypted image)

- The `expand 32-byte k` ChaCha constant and a single **ChaCha core** function that references it.
- Two round-setting thunks (ChaCha8 and ChaCha20) — see [`02`](02-protocol-and-crypto.md).
- A small static **nonce pool** (three 8-byte nonces), selected per call site.
- **X25519 call chain** (recovered by loading the decrypted code + its data/GOT into a disassembler
  with aggressive instruction/scalar-operand analysis, so `adrp/add` constant references resolve):
  - Curve25519 basepoint and a 32-zero-bytes low-order check constant.
  - `crypto_scalarmult_base` → the Montgomery ladder (produces the client's ephemeral public key).
  - `crypto_scalarmult(q, n, point)` → the ladder; its **3rd argument (the point) is the peer/server
    public key** for ECDH.
  - An ECDH + zero-check routine (scalarmult, then compare the result against the 32 zero bytes).
  - A generic key-agreement dispatcher selected by an algorithm tag (an X25519 tag value).
  - The only X25519 context creation **generates** a key pair; it never imports a constant.

## The server public key — the keystone, NOT located

- The historic **1598 key is rotated** — it is **not** in the decrypted image (verified against the
  decrypted bytes, not just the packed file).
- Across the whole X25519 chain, the **peer/server point is always a raw 32-byte buffer taken from an
  object field**, never a `&constant` at any crypto site, and X25519 contexts are only ever created by
  **generating** a key pair. The library carries vendored "shield" protection-SDK log strings: it reads
  like a **vendored crypto + protection SDK that receives all keys from its caller.**
- **Interpretation:** the pinned server public key is **not embedded as a constant inside
  `libsupercell_hayday.so`.** It is supplied by the caller (the game/network glue in `libg.so`, or the
  Flutter/Dart code in `libapp.so`), or it is otherwise materialized at handshake time. Because the
  caller linkage is via registered function pointers (not named cross-library imports) and the crypto
  is reached through obfuscated indirect dispatch, a straightforward byte/xref scan cannot trace the
  `public` argument back to a constant.
- **Where it would be read live:** the natural single interception point is the Montgomery ladder entry
  whose 3rd argument is the point. For a private server the goal is to make that argument be the
  private server's public key. Doing so dynamically requires a hook that survives the anti-tamper
  stack (see [`04`](04-protections.md)); doing so statically requires first finding where the pinned
  key is stored in `libg.so`/`libapp.so` (not completed).

## iOS notes

- The `expand 32-byte k` constant is present; the bootstrap hostname and port are present as plain
  strings in the Mach-O.
- The pinned key could not be found in iOS either (same obfuscation). Note: an iOS arm64 Mach-O is not
  analyzable by Ghidra on Windows (host-tooling limitation — see [`06`](06-methodology.md)).
