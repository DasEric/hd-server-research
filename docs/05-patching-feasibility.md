# 05 — Patching Feasibility

This note records which *modification* strategies are viable for a 1.74.99 private-server client, and
why. The short version: **a static file patch cannot work, a redistributable repackaged APK is blocked
by the protection stack, and only an in-memory patch on a rooted device coexists with the protections —
which is not something you can hand to a friend as an APK.**

## Why a static file patch is impossible

The one value a private-server client must change is the **pinned X25519 server public key** (see
[`02`](02-protocol-and-crypto.md)). For 1.74.99:

- The networking library is **packed** — the code (and any key embedded in it) is **encrypted on disk**
  and only exists in cleartext in RAM after the self-decryptor runs ([`03`](03-client-re.md)). You
  cannot patch bytes that are not present in the file. This is also why the historic key, and all
  static key hunts, came up empty.
- Even post-decryption, the key sits behind obfuscated indirect dispatch, and the code sections are
  **self-CRC'd** ([`04`](04-protections.md) Layer 6). A byte patch of the decrypted-then-repacked code
  would trip the integrity check.

So the 1.43-style "edit the `.so`, repackage, re-sign" approach — which the upstream patcher uses for
1598 — **does not apply to 1.74.99.**

## Why a redistributable repackaged APK is blocked

A repackaged/modified APK is the only form that works on **non-rooted** devices (friends' phones). But:

- **Any** modification requires **re-signing** → trips **Layer 2** (signature self-check): the app
  kills itself at launch with report code `01`. Confirmed on hardware with an *unmodified* re-signed
  base APK.
- Neutralizing the Java signature reporter requires **editing the DEX** → trips **Layer 3** (native
  DEX-integrity): the app dies with a silent `signal 9`. Confirmed: after making the Java reporter a
  no-op (which *did* stop the Java crash — empty crash buffer), the process was still SIGKILL'd by the
  native layer.

This is the catch-22 in [`04`](04-protections.md). To ship a working repackaged APK you would have to
defeat **both** the signature self-check **and** the native integrity/anti-frida machinery — i.e.
defeat the packed native VM. That is the same deep native problem as the server-key hunt, and it was
not solved.

## What *does* work: out-of-process memory access with plain root

A finding that is reusable (and consistent across read and write):

- **Reading** the decrypted process memory with plain Magisk **root** (`dd` on `/proc/<pid>/mem`, **no
  frida, no `ptrace` attach**) does not trip the protection stack: the maps scan sees no injected `.so`,
  `TracerPid` is unchanged by the reader, and no CRC'd bytes change. This is how a decrypted image was
  obtained for analysis.
- **Writing** to `/proc/<pid>/mem` as root was tested for this research and **also works without
  tripping the debugger check**: a root writer opens the memory with the required access **without
  issuing `PTRACE_ATTACH`**, so **`TracerPid` is unchanged** and the self-ptrace watchdog slot is
  untouched. In the test, writing bytes succeeded, read-back matched, `TracerPid` stayed at its baseline
  (the game's own watchdog), and the process survived. A single real byte change was also written and
  then restored with no crash.
- **Caveat (important):** at the moment of the write test the process happened to be in the Android
  **app-freezer** (cached/not actively running), so a *periodic code-integrity thread* could not have
  run in that window. The **write channel itself is proven**; whether an actively-running integrity
  check would notice a *persistent* change to a CRC'd region was **not** conclusively tested, and is the
  main open risk for the in-memory approach. The natural place such a test would run is once a 1.74.99
  server exists to keep the client alive past the splash.

### Why this is not a product

The in-memory approach needs **root on the target device** and applies the change **per launch** (base
address is randomized by ASLR; the patcher resolves it at runtime from `/proc/<pid>/maps`). On the
author's own rooted device this is workable — but it is **not** a redistributable APK a non-rooted
friend can install. The only redistributable form is the repackaged APK, which is blocked above.

## The two conceptual patch sites (for completeness)

If the native stack were defeated, the two equivalent ways to redirect the ECDH to a private server
are:

- **(A)** Overwrite the pinned server public key where it is stored (requires locating it — not done).
- **(B)** Intercept the ECDH scalar-mult call and substitute the point argument with the private
  server's public key (location of that call is known; requires an in-process hook or an in-memory
  trampoline, which trips Layer 5/6 unless done via an undetected channel).

Both still depend on getting code to run or memory to change **inside** the protected process without
tripping Layers 3/5/6 — which, for a *redistributable* artifact, remains unsolved.

## Bottom line

| Approach | Non-rooted / redistributable? | Status |
|---|---|---|
| Static `.so` byte-patch + repackage | Yes | **Impossible** (packed code; self-CRC) |
| Re-signed / DEX-patched APK | Yes | **Blocked** (Layers 2 + 3) |
| In-memory key overwrite (plain root) | No (needs root) | **Channel proven**; integrity-under-load untested; key location unknown |
| In-process hook at the ECDH call | No (needs root + injection) | Trips Layer 5/6 unless via an undetected channel |

For a redistributable 1.74.99 private-server client, all paths currently terminate at **defeating the
packed native anti-tamper VM**, which was not achieved.
