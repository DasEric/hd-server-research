# 00 — Disclaimer & Scope

## What this is

A reverse-engineering **research write-up** about the Hay Day **1.74.99** client, produced in the
context of **personal game preservation**: Supercell announced the wind-down of Hay Day, and the
motivation was to understand whether a self-hosted private server (for playing an owned copy offline /
among friends) is technically feasible for this client version, given that the existing community
tools only support the much older 1.43.150 build.

## What this is **not**, and what it deliberately omits

This repository is documentation only. It intentionally **does not contain**:

- **No** server, dumper, or patcher source code (the upstream tools, or any new ones).
- **No** game binaries — no APK, no XAPK, no IPA, no `.so`/Mach-O files, original or modified.
- **No** decrypted memory dumps or any bytes extracted from the client.
- **No** unpacked resources, assets, DEX/smali, or decompiled output from the APK/IPA.
- **No** running-server address, IP, domain of a private deployment, or any private key.
- **No** ready-to-run circumvention tool, patched client, or step-by-step "defeat the protection" recipe.

What it *does* contain is RE **findings and analysis** — the kind of information found in a security
write-up or a wiki: library layout, which algorithm is used where, the shape of the anti-tamper
stack, and which approaches hit which walls.

## Ethics & legality

- The work was done on a client the author **legally obtained and owns**, on the author's **own
  hardware**, for **interoperability / preservation and educational** purposes.
- Interoperability research and personal preservation are the intent. This is not a tool for piracy,
  cheating on live official servers, or redistributing Supercell's software or assets. Nothing here
  enables playing on, or attacking, Supercell's official infrastructure.
- No cryptographic keys belonging to Supercell are published here. (The *historic* 1598 server public
  key is already public in the upstream project and is referenced only to document that it was
  **rotated** in 1.74.99.)
- Running a private server for software you do not own, distributing modified clients, or
  circumventing technical protection measures may be **illegal in your jurisdiction** and/or violate
  the game's Terms of Service. You are responsible for your own compliance. The authors provide this
  information **as-is, for research**, with no warranty and no encouragement to do anything unlawful.

## Trademarks

"Hay Day" and "Supercell" are trademarks of **Supercell Oy**. This project is independent research and
is **not affiliated with, authorized, endorsed, or sponsored by Supercell**. All references are
nominative, for identification and commentary only.

## Authorship note

All technical analysis and this documentation were produced by **Claude (Anthropic), model
Opus 4.8**. Treat the findings as an AI-assisted research artifact: they reflect what was observed on
one client version on specific hardware at the end of 2026 and may be incomplete or version-specific.
