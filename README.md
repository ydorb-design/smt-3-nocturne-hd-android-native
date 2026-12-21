# Shin Megami Tensei III Nocturne HD Remaster on Peanuts Native

Notes for bringing up Shin Megami Tensei III Nocturne HD Remaster (Switch 1, ATLUS) in
[Peanuts Native](https://github.com/igawa6/peanuts-native), submitted as a game kit to
[peanuts-kits](https://github.com/davdxpx/peanuts-kits).

This repo holds notes only. It never holds game files, keys, firmware, `.nup` files, packs, APKs,
shader tables built from the game, or logs.

## Status

- Kit: [davdxpx/peanuts-kits#10](https://github.com/davdxpx/peanuts-kits/pull/10) (opened 2026-12-21), claim [#8](https://github.com/davdxpx/peanuts-kits/issues/8).
- Plays on the AYN Thor on Turnip 27.0.0-R2 at the game's own 30 fps, no crash.
- Not tried yet: Qualcomm's system driver, the kit as a `.pnk` through the app, past the first area.

## Game

| | |
|---|---|
| Title ID | `01003B0012DC2000` |
| Update | `01003B0012DC2800`, version 196608 (shown in game as 1.0.3) |
| main build ID | `f8098979dbc7f34e8b79194345305ec4` |
| SDK | 10.4.1 |
| Engine | Unity 2019.4.10f1 IL2CPP, FMOD |
| Graphics | NVN, 74,375 shaders read from the game files (compute 54, geometry 5,121, pixel 34,481, vertex 34,719); all 82,869 translated Vulkan modules pass spirv-val |

## Memory layout

The survey's smaller guess fails on other Unity 2019.4 / SDK 10 games, so the kit starts from the layout of
NEO: The World Ends with You (same Unity and SDK): a 12.38 GB alias region and a 2 GB stack region.
Measured on Nocturne: the game used up to 3.25 GB of it and nothing was refused. App memory peaked at
2,882 MiB, GPU memory at 565 MiB.

## AYN Thor results (2026-12-21)

AYN Thor (Snapdragon 8 Gen 2, Adreno 740, Android 13), Turnip 27.0.0-R2.

- Play run: 12 minutes from a fresh save through the opening into free movement. No crash, no `[RED]` lines.
  30.0 fps average, median frame 33.35 ms, 95% under 34.7 ms, game speed 100%.
  Some stutter on the very first run while the shader cache fills.
- Smoke route: recorded from the play run (the opening, then about a minute of walking; frame 5400 by 220 s).
- Scripted replay (`scripts/device_smoke.py`, two runs): both reached free movement by 230 s,
  30.2 / 30.17 fps, p95 34.85 / 36.11 ms, no new `[RED]`, 0 shaders missing.

## Gotchas

- A fresh Peanuts app on the Thor asks a one-time bottom-screen "menu layout" question. Answer it by hand
  before any scripted replay, or the replay stalls.
- Peanuts now takes new game profiles as kits in peanuts-kits, not as profile PRs to peanuts-native.
