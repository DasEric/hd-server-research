# hd-server-research

Reverse-engineering **research notes** on the Hay Day **1.74.99** game client (Android, and
partial iOS), written while investigating whether the community private-server tooling for the
old **1.43.150 / build 1598** client could be ported forward.

This repository is **documentation only**. It contains **no** server, dumper, or patcher code, **no**
game binaries, **no** decrypted dumps, **no** unpacked APK/IPA content, and **no** server addresses
or keys of a running server. It exists so that others interested in Hay Day game preservation have a
written record of what was found, what was tried, and where the walls are — so nobody has to redo
the dead ends from scratch.

The project is **archived as research**. Active work (for the author) continues on the old
**1.43.150** client, which the existing community tooling already supports.

---

## Credits

- The original private-server stack — **hd-server**, **hd-dumper**, **hd-patcher** — was created by
  **eliaswen**: <https://github.com/eliaswen/hd-server>. That project targets Hay Day
  **1.43.150 (build 1598)**. **None of that code is included here.** All protocol/crypto context in
  these notes that describes the 1598 design is a summary of, and credit goes to, that upstream work.
- This repository is **independent research** about a *different, newer* client version (1.74.99) and
  is not affiliated with or endorsed by the upstream author.

## Authorship

**All reverse-engineering, analysis, and documentation in this repository was performed by Claude
(Anthropic), model Opus 4.8**, working from the author's own legally-obtained client and hardware.
The human author directed the research, operated the physical device, and curated/redacted these
notes; the technical investigation and this write-up are the model's work.

---

## Scope & ethics

See [`docs/00-disclaimer-and-scope.md`](docs/00-disclaimer-and-scope.md) in full. In short:

- Purpose is **personal game preservation and education** — understanding a client whose official
  servers are being shut down.
- This repo **does not distribute** any circumvention tool, cryptographic key, patched client,
  copyrighted binary, or extracted game asset. It describes findings at the level of an RE write-up.
- "Hay Day" and "Supercell" are trademarks of Supercell Oy. This project is not affiliated with,
  authorized, or sponsored by Supercell.

## Reading order

| Doc | What it covers |
|-----|----------------|
| [`docs/00-disclaimer-and-scope.md`](docs/00-disclaimer-and-scope.md) | Legal/ethical scope, what is and isn't here |
| [`docs/01-overview.md`](docs/01-overview.md) | The goal, the 1.43→1.74 version gap, high-level status |
| [`docs/02-protocol-and-crypto.md`](docs/02-protocol-and-crypto.md) | Supercell TCP frame format, the 1598 handshake/crypto, and the measured 1.74.99 crypto |
| [`docs/03-client-re.md`](docs/03-client-re.md) | Native library layout, code packing, where the crypto lives, the X25519 call chain |
| [`docs/04-protections.md`](docs/04-protections.md) | The full multi-layer anti-tamper stack, with evidence |
| [`docs/05-patching-feasibility.md`](docs/05-patching-feasibility.md) | Why a static patch is impossible, the in-memory write channel, and the signed/modded-APK experiments |
| [`docs/06-methodology.md`](docs/06-methodology.md) | How the analysis was done (methods and tool classes, no payloads) |
| [`docs/07-open-questions.md`](docs/07-open-questions.md) | What remains unsolved and the candidate routes |

## One-paragraph summary

Hay Day 1.74.99 moved its networking/crypto out of `libg.so` into a new, **packed** (self-decrypting)
native library, and wrapped the whole client in a professional, multi-layer anti-tamper stack:
APK-signature self-check, native DEX-integrity check, a native anti-debug/anti-frida layer
(self-ptrace watchdog + an obfuscated control-flow-flattened VM that also self-CRCs its own code),
and on-disk code encryption. The session crypto was recovered (standard ChaCha, with the client using
**ChaCha8** for message streams; X25519/NaCl present; three static nonces identified). The **pinned
X25519 server public key** — the one value a private-server client must be made to use — was **not**
located statically: Supercell rotated it and it is reached only through the obfuscated indirect
dispatch. Reading/writing the decrypted process memory with plain root was shown to work without
tripping the debugger check, but every *redistributable* modification path (re-sign / repackage the
APK) is killed by the signature and native-integrity layers. These notes document all of that in
detail.
