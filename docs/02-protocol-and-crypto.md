# 02 — Protocol & Crypto

This note summarizes the Supercell wire format, the **1.43.150 (build 1598)** crypto design (as
implemented by the upstream community server — credit: eliaswen), and the crypto actually **measured
in the 1.74.99 client**. It is reference material, not an implementation.

## Wire frame format (Supercell TCP)

```
type (2 bytes) | length (3 bytes) | version (2 bytes) | payload
```

- Message type ranges (1598 convention): **server** messages 20000–29999, **client** 10000–19999.
- The **login** message in 1598 is type **10101** (client public key + a sealed challenge/nonce/body).
- A bootstrap step precedes the game TCP connection: the client fetches an `env_settings` document over
  HTTP that returns the server host/port. The 1598 client defaults to a Supercell bootstrap host and
  **refuses private IPv4 ranges** (10/8, 127/8, 172.16–31, 192.168/16) unless patched.

## 1598 handshake & crypto (upstream design — context)

The client and server implement the same scheme (reference: upstream `protocol/crypto.rs`):

- **Key exchange:** `shared = HChaCha22( X25519(secret, public), zeros[16] )` → the session key. The
  **server public key is the X25519 "point."** HChaCha here uses **22 rounds**.
- **Nonce:** `Blake2b` with a 24-byte output.
- **Stream cipher:** `sub = HChaCha22(key, nonce[0:16])`; then ChaCha with **18 rounds** per 64-byte
  block, DJB layout (64-bit LE counter starting at 0 + 64-bit nonce from `nonce[16:24]`).
- **seal/open:** ChaCha-stream XOR + **Poly1305** tag (first 16 bytes), i.e. a secretbox construction.
- The round counts (22 / 18) are intentionally version-specific and are verified against native code —
  which is exactly why a port must re-measure them.

**The one value a private server needs the client to use:** because the session key is
`HChaCha(X25519(client_ephemeral_secret, SERVER_PUBLIC), …)`, the client must be made to use the
**private server's** X25519 public key as that point. The server then holds the matching secret and
derives the same session key. You cannot instead "present Supercell's key" — nobody but Supercell has
the matching private key. Hence the patcher's core job is substituting the **pinned server public
key** in the client. This is why locating that key in 1.74.99 is the keystone.

The historic 1598 server public key (public in the upstream project; shown only to document that it
was rotated) is `b5b0544f…704341`. It is **confirmed absent** from the 1.74.99 decrypted image.

## 1.74.99 crypto — what was measured

Measured from a decrypted in-memory image of the new networking library (see
[`03-client-re.md`](03-client-re.md) for how the image was obtained):

- **ChaCha core — standard, bit-exact.** The core routine was compared against a reference ChaCha for
  rounds 8/12/18/20/22 and matched exactly. Layout: constant `expand 32-byte k` | key (8 words) |
  counter (2 words, starts 0) | **8-byte nonce** (2 words); quarter-round rotations 16/12/8/7. The
  round count is a plain parameter to the core.
- **Round count — ChaCha8 for message streams.** Every message-crypto call site routes through a thunk
  that sets the round parameter to **8** → the stream cipher is **ChaCha8**. A **ChaCha20** variant
  (a second thunk setting 20) also exists and is reached indirectly. These are the only two
  round-setting thunks in the image. This **differs from 1598** (which used HChaCha22 / ChaCha18 for
  the equivalent roles), so a 1.74.99 server must match the new counts.
- **HChaCha subkey round count** (used in the key-exchange/subkey derivation) was **not** re-measured
  for 1.74.99; it is a separate routine.
- **Static nonces.** The message-crypto sites read an 8-byte nonce from a small static pool; three
  distinct nonces are used, selected by call site. The **session key is runtime-derived** (held on the
  stack), not static. The `expand 32-byte k` constant is present in the decrypted image.
- **X25519 present (NaCl / ref10).** The ed25519 group order **L** and the Curve25519 **basepoint**
  (`09` followed by 31 zero bytes) appear in the decrypted image, confirming a standard X25519/NaCl
  implementation inside the library.

## What a 1.74.99 server port would still need

- Confirm the **HChaCha** round count and the exact subkey/nonce derivation for 1.74.99.
- Re-map the **message catalogue** (types may have shifted across 31 minor versions) and the login
  handshake.
- Re-derive the data tables and the native data-type registry for the 1.74.99 `libg.so`.
- And, upstream of all of that, obtain the **pinned server public key location** (the keystone that was
  not solved — see [`03`](03-client-re.md) and [`07`](07-open-questions.md)).
