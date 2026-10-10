# Historical benchmark — Bons and Furious 1.0.21

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 205-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Measured 30 September 2026. Current release results: [[Whole-modpack benchmark]].

# Whole-modpack benchmark

The project pages quote one number per patch, each measured in its own fixture. This page is the other kind of measurement: the same 470-mod pack run with Bons and Furious 1.0.21 and with the mod removed, on the same PC, with the same world seed, 4 matched runs per version. It was measured on 30 September 2026 with the published 1.0.21 JAR (SHA-256 `335632b1…`).

The short version: in this pack the mod makes world generation about 8 times faster and gets a new world ready about 4 times sooner, cuts the singleplayer server's tick time by a quarter, raises the frame rate where the processor is the limit and removes stutter where the graphics card is, and costs nothing at start-up or in memory.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/BonsUnleashed/bons-and-furious/images/benchmark-1.0.21/10-whole-pack-world-generation.png">
  <img alt="Whole modpack: world generation with and without Bons and Furious 1.0.21, six panels with the four runs of each version" src="https://raw.githubusercontent.com/wiki/BonsUnleashed/bons-and-furious/images/benchmark-1.0.21/10-whole-pack-world-generation-light.png">
</picture>

## What was compared

| | With | Without |
|---|---|---|
| Mod files | the pack's 469 server / 508 client mods plus `bons_and_furious-1.0.21.jar` | the same mods without the jar |
| Config | written by the mod from its defaults: 84 of 84 switches on | none |

One private add-on in the pack (Kismet Gigabyte) declares Bons and Furious as a required dependency; the runs without the mod used a copy of it with only that declaration removed (every other file in the jar identical). No run logged an error from it.

Two extra server runs locate the gain: one with the jar installed and every switch off, one with every switch on except the three vanilla terrain switches (`terrain_density_memo`, `terrain_final_density_reuse`, `terrain_surface_estimate_share`).

## Dedicated server: generating new terrain

A copy of the pack's own dedicated server (16 GB heap, its usual G1 flags) creates a fresh world and pre-generates two 16 × 16 chunk areas far from spawn with Chunk Pregenerator, 512 new chunks in all. Medians of 4 runs; every run is in the table further down.

| | With | Without | Change |
|---|---:|---:|---:|
| 512 new chunks, wall time | 145 s | 1,195 s | −88 % |
| Chunks per second | 3.53 | 0.43 | 8.2× |
| First 4 chunks of a brand-new world | 36 s | 324 s | −89 % |
| Processor time per chunk | 0.83 s | 4.09 s | −80 % |
| Memory allocated per chunk | 395 MB | 4,150 MB | −90 % |
| Garbage-collection pause time per chunk | 2.0 ms | 3.5 ms | −42 % |
| Server start-up | 120 s | 121 s | none |
| Live heap after start-up | 2.12 GB | 2.14 GB | none |

The slowest run with the mod (148 s) beat the fastest run without it (1,190 s). Without the mod, generation waits on one worker thread placing structures: Lithostitched's placement conditions evaluate density functions (terrain-height queries) for many candidate positions per structure, one chunk at a time, while the other workers idle. That is the path the terrain switches make cheaper.

**Where the gain comes from.** With the jar installed and every switch off, the 512 chunks took 1,262 s (no speed-up). With only the three terrain switches off, 1,155 s. Essentially the whole world-generation gain in this pack is those three switches; the other 81 target rendering, mobs, ships, sounds and other mods' paths.

## Singleplayer: a new world

The pack's client as played (Complementary Unbound r5.7.1 with Euphoria Patches 1.8.6, 19 resource packs including Fresh Animations, Distant Horizons 3.3.2, render distance 11), window 1920 × 1080, FPS cap removed. Each run creates a new world from the same seed and runs a fixed script in spectator mode: 60 s above spawn while the world generates, a 90 s straight flight east at sprinting speed (5 blocks per second) into never-generated terrain, then a fixed overlook and a scene with 64 no-AI mobs.

| | With | Without | Change |
|---|---:|---:|---:|
| Game launch to world start (mods, resources) | 137 s | 136 s | none |
| "Preparing spawn area" (the game's own timer) | 56 s | 268 s | −79 % |
| World start to standing in the world | 128 s | 341 s | −63 % |
| Game launch to standing in the world | 264 s | 478 s | −45 % |
| Flight: chunks loaded within render distance of the player (of 529), mean | 446 | 327 | +36 % |
| Flight: fewest chunks around the player | 345 | 97 | 3.6× |
| Flight: share of time with 90 % of the view loaded | 44 % | 17 % | |
| Fully generated chunks saved after the 4-minute session | 1,246 | 940 | +33 % |
| Distant Horizons LOD records after the session | 2,584 | 2,002 | +29 % |
| Integrated-server tick time while arriving / flying | 14.1 / 11.7 ms | 18.7 / 15.3 ms | −25 % / −24 % |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/BonsUnleashed/bons-and-furious/images/benchmark-1.0.21/12-whole-pack-flight.png">
  <img alt="Chunks loaded around the player during the 90-second sprint, with and without the mod" src="https://raw.githubusercontent.com/wiki/BonsUnleashed/bons-and-furious/images/benchmark-1.0.21/12-whole-pack-flight-light.png">
</picture>

Frame rate during these sessions is not comparable between the two versions: with the mod about a third more terrain is loaded and drawn around the player, so the mod's runs did more rendering work. Those averages are left out on purpose.

## The same scene, drawn by both versions

Both versions load a copy of one saved world (made by a run with the mod: 1,245 chunks, its Distant Horizons data and the 64-mob scene) with Distant Horizons' distant generation switched off, so nothing new is generated and every run draws the same chunks and mobs. Distant Horizons still finished LOD records for already-saved chunks, slightly more with the mod (2,798 against 2,657 rows), so the mod's runs drew a little more, not less.

| Same scene, medians of 4 | With | Without | Change |
|---|---:|---:|---:|
| 64 animated mobs: average FPS (GPU 37 % busy) | 72.6 | 66.1 | +10 % |
| 64 animated mobs: 1 % low FPS | 40.3 | 34.8 | +16 % |
| 64 animated mobs: 99th-percentile frame time | 22.7 ms | 26.0 ms | −13 % |
| Overlook: average FPS (GPU 99 % busy) | 171.8 | 171.0 | none |
| Overlook: 1 % low FPS | 88.7 | 68.6 | +29 % |
| Overlook: 99th-percentile frame time | 10.2 ms | 12.4 ms | −18 % |
| First 30 s after joining: average FPS | 116.5 | 96.6 | +21 % |
| Integrated-server tick time, overlook / mobs | 10.3 / 9.7 ms | 13.9 / 13.4 ms | −26 % / −27 % |
| Existing world: world start to standing in it | 74 s | 77 s | −4 % |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/BonsUnleashed/bons-and-furious/images/benchmark-1.0.21/11-whole-pack-same-scene.png">
  <img alt="The same scene with and without the mod: frame rate, 1 percent lows and tick time, six panels" src="https://raw.githubusercontent.com/wiki/BonsUnleashed/bons-and-furious/images/benchmark-1.0.21/11-whole-pack-same-scene-light.png">
</picture>

Where the processor is the limit the mod raises the frame rate; where the graphics card is the limit the average cannot move and the mod removes the stutter instead (the 1 % low). Nothing was being generated in these runs, so the tick-time rows are the ordinary running cost of the pack's singleplayer server.

## Same world, faster

Biomes were identical in every compared chunk section (24,288 sections per pair of worlds). Block content differs by about 7 % of sections between any two runs of this pack, including two runs of the same version with identical settings (underground ores, cave plants, one structure that depends on thread timing). Pairs with and without the mod differ by the same 7 %. The mod changes how fast the world is made, not what is made.

## Every run

Dedicated server, in the order the runs were made:

| Run | Version | Start-up (s) | First 4 chunks (s) | 512 chunks (s) | Chunks per s | CPU-s per chunk | MB per chunk | Live heap (MB) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | with | 127.5 | 36.3 | 144.7 | 3.54 | 0.83 | 395 | 2,121 |
| 2 | without | 123.1 | 323.1 | 1,190.0 | 0.43 | 4.02 | 4,146 | 2,139 |
| 3 | without | 119.3 | 318.9 | 1,197.7 | 0.43 | 4.20 | 4,126 | 2,153 |
| 4 | with | 118.6 | 35.3 | 145.7 | 3.51 | 0.84 | 396 | 2,152 |
| 5 | with | 121.7 | 35.8 | 140.1 | 3.66 | 0.80 | 388 | 2,123 |
| 6 | without | 119.2 | 335.6 | 1,241.5 | 0.41 | 4.16 | 4,258 | 2,134 |
| 7 | without | 129.3 | 323.9 | 1,192.6 | 0.43 | 3.92 | 4,153 | 2,137 |
| 8 | with | 119.0 | 37.3 | 148.2 | 3.46 | 0.83 | 407 | 2,121 |
| extra | every switch off | 136.7 | 350.9 | 1,261.8 | 0.41 | | | |
| extra | only the 3 terrain switches off | | | 1,155.3 | 0.44 | | | |

Singleplayer, new world:

| Run | Version | Start-up (s) | Spawn area (s) | World start to in game (s) | Flight chunks, mean / fewest | Chunks saved |
|---|---|---:|---:|---:|---|---:|
| 1 | with | 147.8 | 57.1 | 130.1 | 445 / 344 | 1,246 |
| 2 | without | 135.5 | 264.6 | 338.1 | 328 / 97 | 933 |
| 3 | without | 137.1 | 273.0 | 347.8 | 322 / 97 | 928 |
| 4 | with | 137.0 | 56.3 | 127.4 | 453 / 356 | 1,286 |
| 5 | with | 135.5 | 55.9 | 126.7 | 446 / 345 | 1,246 |
| 6 | without | 136.9 | 267.0 | 341.8 | 326 / 93 | 946 |
| 7 | without | 135.7 | 268.6 | 341.0 | 329 / 110 | 949 |
| 8 | with | 136.1 | 55.8 | 127.9 | 446 / 344 | 1,245 |

Singleplayer, the same scene:

| Run | Version | 64 mobs, average FPS | 64 mobs, 1 % low | Overlook, average FPS | Overlook, 1 % low | Overlook tick (ms) | First 30 s, average FPS |
|---|---|---:|---:|---:|---:|---:|---:|
| 1 | with | 68.6 | 39.7 | 171.6 | 89.1 | 10.7 | 116.9 |
| 2 | without | 66.0 | 35.2 | 170.2 | 66.0 | 14.3 | 97.0 |
| 3 | without | 65.3 | 34.7 | 171.7 | 71.7 | 13.2 | 96.2 |
| 4 | with | 73.1 | 40.8 | 172.0 | 90.7 | 10.8 | 115.1 |
| 5 | with | 73.7 | 40.8 | 171.1 | 88.3 | 9.5 | 116.0 |
| 6 | without | 67.9 | 33.8 | 170.0 | 66.9 | 13.6 | 92.5 |
| 7 | without | 66.3 | 35.0 | 171.7 | 70.4 | 14.1 | 99.4 |
| 8 | with | 72.2 | 38.7 | 172.1 | 86.2 | 9.8 | 118.4 |

## Method

- PC: AMD Ryzen 9 5900X, 64 GB RAM, GeForce RTX 3080, Windows 10. Temurin 21.0.12.1 (the pack's JDK), Forge 47.4.16.
- Server: a copy of the pack's dedicated server (mods hard-linked, configs copied), `-Xms16G -Xmx16G` with the pack's G1 flags, a fresh world with seed 2026091605, 30 s settle, live heap from a full-collection class histogram, then Chunk Pregenerator areas: a 2 × 2 warm-up (reported above as the first 4 chunks) and two 16 × 16 areas. Per area: wall time, JVM processor time, processor time of every other process on the machine (an interference check), allocation and pauses from the GC log.
- Client: a copy of the client instance (every active mod, the active resource packs and shader pack, config and options; stateful folders restored from a pristine copy before every run), the launcher profile's JVM flags (18 GB generational ZGC), a fixture mod that records every frame start, every integrated-server tick and a chunk sample every 10 client ticks, plus `nvidia-smi` once a second.
- Order: with, without, without, with, with, without, without, with, for every series, with one unmeasured warm-up run before each. Nothing else ran on the PC apart from the test harness and the editor session that started it.
- Statistics: medians of 4 runs per version, every run listed above, an exact two-sided permutation test on the difference of means. Every change quoted above has non-overlapping ranges (p = 0.029, the smallest value possible with 4 + 4 runs). Rows marked "none" did not differ significantly.
- Limits: one PC, one pack, one seed. Packs without structure mods that query terrain height will gain less in generation; packs with other supported mods will differ.

The medians on this page and the charts are generated by script from the same run files; nothing is estimated or entered by hand. The harness, the probe and the analysis were prepared with AI assistance, as disclosed on the project pages.
