# 06 — Methodology & Environment

How the analysis was carried out, at the level of **methods and tool classes**. No scripts, payloads,
dumps, or private configuration are included — those were deliberately left out of this repository.

## Guiding approach

The client defeats the easy routes, so the investigation combined four complementary techniques, each
chosen to **side-step** a protection layer rather than fight it head-on:

1. **Static disassembly** of a **decrypted** image (not the packed file).
2. **CPU emulation** of the obfuscated constructor/VM, to read its intent without running the real
   anti-tamper environment.
3. **Out-of-process root memory access** (read, and a controlled write test) to get decrypted bytes and
   to test the patch channel — without `ptrace`, so the debugger check stays quiet.
4. **DEX decompile / rebuild / re-sign experiments** to characterize the signature and native-integrity
   layers (these confirmed the repackaging path is blocked).

## Why the packed library needs a decrypted image

The networking library's code is encrypted on disk and decrypts in RAM ([`03`](03-client-re.md)).
Static tools over the shipped file see garbage in the code section. The workaround was to analyze a
**decrypted image captured from process memory**, loaded into a disassembler as a raw ARM64 image at a
known base, with aggressive instruction-finding and scalar-operand analysis enabled so that
`adrp/add` constant references resolve and the crypto constants/strings become navigable.

## Root memory dump / write (no ptrace)

- The decrypted image was obtained by reading `/proc/<pid>/mem` as **root**, page-aligned, over the
  library's mapped segments (addresses taken from `/proc/<pid>/maps`, re-read each launch because of
  ASLR). This uses **no frida and no `PTRACE_ATTACH`**, so none of the anti-tamper layers trip.
- The **write** channel was validated the same way (root `/proc/<pid>/mem` write): writes land,
  `TracerPid` is unchanged, the process survives. See [`05`](05-patching-feasibility.md) for the result
  and its caveat (the process was frozen during the test, so an *active* integrity check was not
  exercised).

## Emulation of the obfuscated VM

Reading the control-flow-flattened VM by hand is impractical, so it was **emulated** (a user-space ARM64
CPU emulator, with the library's relocations applied and its small libc surface stubbed). A clean
emulated CPU is not frida and has no `TracerPid`, so the VM's environment checks simply do not fire;
running it exposes its **string-pool decryptor** and therefore the protection's intent in cleartext.
This is what revealed the check inventory in [`04`](04-protections.md) Layer 6, and confirmed the
constructor is the **anti-tamper + string decryptor**, not the key setup.

## DEX experiments

- The base APK was decompiled to smali, the Java tamper-reporter chokepoint was identified and made a
  no-op, and the APK was rebuilt and re-signed with a throwaway debug key.
- Installing and launching this, and separately an **unmodified** re-signed APK, is what produced the
  Layer-2 (signature, report code `01`) and Layer-3 (native silent `signal 9`) evidence.
- Tool classes used: an APK decompiler/rebuilder, a v2/v3 APK signer, `keytool`, and `adb`. (Names
  intentionally generic; nothing from these runs — no decompiled source, no rebuilt/ signed APK — is in
  this repo.)

## Host-tooling limitations worth recording

- **Ghidra on Windows** analyzes PE/DOS natively and can import an ELF via headless analysis, but its
  Windows build/providers would **not** take an ARM64 **raw-binary** image through the REA tooling, and
  it cannot analyze the **iOS Mach-O** on Windows at all. Practical implication: for the decrypted ARM64
  raw image, the usable path on Windows was **standalone Ghidra (GUI/headless)** plus **emulation**;
  macOS/Linux Ghidra or IDA would be needed for the iOS side.
- The physical analysis device was a **rooted native-arm64 Android phone running Android 14
  (LineageOS) with Magisk/Zygisk.** `minSdk 32` means the client will not install on Android 11, so a
  reasonably modern Android target is required. (A specific detail that cost time: on the Exynos SoC
  used, frida **17.x** service-start hard-reboots the 3.18 kernel; the 16.x line was stable. Recorded
  only as a gotcha — no frida payloads are included.)
- Shell/`adb` gotcha on the Windows host: Git-Bash path mangling must be disabled for `adb` commands
  that carry Android paths, or pushes silently write nothing; host-side file arguments must be given as
  Windows paths.

## What was intentionally not kept in the repo

Dumps, the raw/decrypted images, decompiled smali/source, rebuilt or signed APKs, any IP/host of a
private deployment, and all tool binaries live **outside** this repository by design. This repo is the
write-up, not the workbench.
