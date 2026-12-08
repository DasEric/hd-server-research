# 04 — Anti-Tamper / Protection Stack

Hay Day 1.74.99 is wrapped in a professional, multi-layer anti-tamper stack. This is the main reason
a private-server port is hard. Each layer is described with the evidence that revealed it. No bypass
payloads are provided; this is a map of the terrain.

## Layer 1 — Obfuscation (blocks static analysis)

The native handshake / key-setup code is heavily obfuscated. A disassembler merges much of it into one
large (~64 KB) constructor-like blob; linear disassembly desyncs (data interleaved with code); key
constants (the server key, even the ChaCha round count) are **computed/obscured** rather than emitted
as plain immediates. The big blob is a **control-flow-flattened (CFF) virtual machine**: a state
register is compared against many computed 32-bit constants, each handler sets the next state and
branches back to a dispatch head.

## Layer 2 — APK signature self-check (blocks re-signing)

**Re-signing the original, *unmodified* base APK with a different key** (zipalign + a v2/v3 signer, no
code change) and installing it makes the app **self-destruct ~0.5 s after the splash screen**.

- Observed crash: a Java `FATAL EXCEPTION` from the obfuscated protection package `qxthkgkx`
  (exception class and a numeric report code), followed by `died: signal 9`.
- A *different signing certificate alone* is therefore detected. The mechanism is described under
  Layer 4.

This was reproduced on real hardware for this research: an unmodified base APK re-signed with a debug
key installs cleanly (the package manager accepts any valid signature) but the **app** kills itself at
launch with report code `01` (= signature mismatch).

## Layer 3 — Native integrity check (blocks DEX / code modification)

A **DEX-patched** base (rebuilt with apktool and re-signed) dies with a **silent `signal 9`** — **no**
Java exception, **no** `qxthkgkx` crash, **no** native crash dump: a deliberate self-kill that detected
the modified `classes*.dex`. In other words, even after the Java-level kill of Layer 4 is neutralized,
a **native** layer independently terminates the process because the DEX changed.

- **Catch-22:** you cannot re-sign without tripping Layer 2, and you cannot modify the DEX (needed to
  neutralize the Java protection) without tripping Layer 3. The straightforward **DEX-patch /
  repackaging path is therefore a dead end** for a redistributable client.

## Layer 4 — Anti-debug / tamper reporter, Java part (`qxthkgkx`)

An obfuscated protection package (observed as `qxthkgkx` in the base DEX) is the **Java side of the
reporter**. Its structure, as read from the disassembled smali:

- A `Thread` subclass whose `run()` loops a handful of times, polling a native-set value and reading a
  **report string from a pipe** whose read-end file descriptor is stored in a static field (the fd is
  set by a native protection library).
- A reporter method takes that report string, maps the **first characters (hex) through a switch to a
  specific exception class** (different codes → different exception types; e.g. one code → "signature"),
  logs `Exiting:`, and feeds the exception to the default **uncaught-exception handler** → the process
  dies. This reporter method is the **single Java chokepoint** for the forced crash; its only caller is
  the watchdog thread.
- The **detection itself is native**: the native protection library writes a code into the pipe; the
  Java watchdog merely reads it and performs the kill.

Observed in this research: neutralizing the Java chokepoint (making the reporter a no-op) **does**
remove the Java crash (the crash buffer stays empty) — but the process is then killed by **Layer 3's
native `signal 9` anyway**, because performing that edit required modifying the DEX. So the Java layer
is not the real enforcement; it is a slower, secondary reporter in front of native enforcement.

## Layer 5 — Native anti-frida (the hard runtime check)

- Merely running a bare `frida-server` on the device (even renamed, on a custom port, **with no
  attach**) gets the app killed within a few seconds — the protection periodically **scans for the
  frida-server process / its artifacts**.
- Injecting a frida agent **in-process** crashes the spawned process with a **native SIGSEGV very
  early (pre-ART, in the library's init)** at a fixed fault address. This is an **indirect call through
  a VM-computed function pointer** that in-process instrumentation perturbs → a branch into garbage. It
  is not a simple boolean flag that can be flipped.
- The app also reads `/proc/self/net/tcp` and `/proc/net/unix`, consistent with scanning for frida's
  default listening port / unix sockets.

**What was found NOT to be detected:** plain Magisk **root** by itself, running under **ARM
translation**, and an **emulator** are not what the app kills on — the original app runs fine rooted.
The kill is specifically about **frida / in-process instrumentation / tampering**.

**Undetected instrumentation that did work (for dynamic analysis only):** a Zygisk-injected,
gadget-based approach (a Magisk/Zygisk module that injects a patched gadget) runs **without** the
pre-ART SIGSEGV and without the Java crash — because Zygisk injection leaves **no inline hooks in the
checksummed code and no tell-tale injected `.so`** for the maps scan to flag. However, under that
gadget the client **stalled before networking** (reached the splash and made zero `connect()` calls
within a long window), so the live login handshake was never captured. (No payloads for this are in the
repo; it is recorded as a methodology result.)

## Layer 6 — Self-integrity VM (environment + code CRC)

The obfuscated VM constructor was understood by **emulating** it (running its own string-pool
decryptor in a CPU emulator, which exposes the protection's intent in cleartext — a clean emulated CPU
is not frida, so the environment checks that crash the real client are simply absent). Its checks:

- **Injected-library scan:** open `/proc/self/maps` and inspect the pathname of every mapped file
  (catches injected `.so`s / frida).
- **Debugger/ptrace detection:** parse `TracerPid:` from `/proc/self/status` (non-zero ⇒ traced).
- **Code integrity / self-CRC:** it walks its own ELF (including custom code sections) and checksums the
  code, so any byte patch in those sections trips it.
- **Environment probe** via system properties, and **re-protect/patch primitives** (`mprotect`,
  cache flush).
- **Response:** a cascade of `exit()` gates with distinct codes; the in-process-frida SIGSEGV is the
  native arm of the same machinery.

**Key consequence:** the protection is **integrity + environment based, not a single boolean**. There
is no one branch to flip. Any on-disk edit to the code sections (including a server-key overwrite) must
be accompanied by neutralizing the self-CRC — or the modification must be applied **in memory after
decryption**, where it is not covered by the on-disk file check (see [`05`](05-patching-feasibility.md)).

## Self-ptrace watchdog (observed at runtime)

At runtime the main process shows a **non-zero `TracerPid`** pointing at a **child of the game itself**,
and the process disguises its own `comm` name to resemble an unrelated system process. In other words
the app **ptrace-attaches to itself** via a watchdog child, so no external debugger can attach (only one
tracer is allowed). This is expected baseline behavior for the protected client, not something an
analyst introduced.

## Summary table

| Layer | What it stops | Enforcement |
|---|---|---|
| 1 Obfuscation / CFF VM | Reading the code statically | passive |
| 2 Signature self-check | Re-signing the APK | Java report code (→ crash) |
| 3 Native DEX-integrity | Editing the DEX | native `signal 9` |
| 4 `qxthkgkx` reporter | (front-end for native detections) | Java uncaught-exception kill |
| 5 Native anti-frida | In-process instrumentation / frida-server | pre-ART native SIGSEGV + periodic scan |
| 6 Self-integrity VM | Patching code sections / debugging / injected libs | `exit()` gate cascade + self-CRC |
| — Self-ptrace watchdog | External debuggers attaching | occupies the single tracer slot |

Together these mean: the client resists both **static** key extraction (Layers 1/6 + packing) and
every **redistributable modification** (Layers 2/3), while **in-process** dynamic analysis trips Layer
5. Only **out-of-process, root-level, no-ptrace** access (reads, and as shown in [`05`](05-patching-feasibility.md),
writes) coexists with the stack — but that is not a redistributable artifact.
