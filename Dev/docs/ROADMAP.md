# Roadmap

Current baseline: **v0.1.0 (`Clean-Room Cartridge, Launcher & DualSetup8 Installer`)** | Next target: **v0.2.0 (`Multi-Scene Lockstep & Audio DSP`)** | See [CHANGELOG.md](../../CHANGELOG.md) for release notes.

## 1. North Star Goal

Deliver **Going Gold (`v1.0.0` on `win-x64`)** as the flagship clean-room proving ground for `reCart` and `reEngine`: a bit-authentic, `100%` pure-static `60.0988 Hz` recompilation of `IronFrame OuterFortress (Cart) 01` verified start-to-escape across all four production render backends (`OpenGL`, `Vulkan`, `DirectX 12`, `ParallelCpu`), preserving authentic simulation by default while offering modern opt-in enhancements.

```mermaid
flowchart LR
    V010["v0.1.0: Clean-Room Cartridge & Launcher (Shipped)"] --> V020["v0.2.0: Multi-Scene Lockstep & Audio DSP"]
    V020 --> V030["v0.3.0: Quad-Backend, SubTick & Vaults"]
    V030 --> V040["v0.4.0: 100% Pure-Static Endgame & Packs"]
    V040 --> V100["v1.0.0: Going Gold (win-x64)"]
    V100 --> V200["v2.0.0+: 10-Platform, Replay, Remix & Netplay"]
```

## 2. Active In-Dev Milestone: `v0.2.0` — Multi-Scene Lockstep & `$0380` Audio DSP *(Aligned to `reCart v0.2.0–v0.3.0`)*

- **Cornerstone Theme:** Achieve cycle-synchronized multi-scene parity and studio-clean Blip-buffer audio classification.
- **Critical-Path Dependency:** `MG-301` is gated on `reCart v0.2.0` and `reCart v0.3.0` (`reCartOne` is currently at `v0.1.4`, targeting `0.2.0` next).
- **Key Deliverables:**
  - [ ] Certify `5`-scene (`650`-frame) execution lockstep with zero mismatches under `reCart`'s cooperative scheduler and Tier 3 bring-up.
  - [ ] Classify `BANK_06` `$0380` `BGM`/`SFX` cues cleanly for host sliders and Sound Test jukebox.
  - [ ] Validate `RCARTQS2` quick-save/restore parity across bank transitions.

## 3. Upcoming Milestones

- **`v0.3.0` — Quad-Backend Presentation, Opt-In `120–240 Hz` Smoothing & Vaults** *(Aligned to `reCart v0.4.0–v0.5.0` + `reEngine v0.7.0–v0.8.0`)*
  - **Cornerstone Theme:** Deliver full visual/UX polish without altering `60.0988 Hz` simulation defaults.
  - **Key Deliverables:** Certify `ParallelCpu` `1x` bit-exactness plus `Vulkan`/`DirectX 12`/`OpenGL`; add opt-in `>8`-sprite flicker removal (`$2002.5` untouched), split-safe `120–240 Hz` `SubTick` scrolling, `8px` overscan + `hudAnchorMode`, and Hor+ `16:9`/`21:9` side-wings; wire the 10-rail controller overlay, Dynamic Prompts, Save Vault + 1-Step `F5`/`F9` Undo, and Password Vault.

- **`v0.4.0` — `100%` Pure-Static Endgame, Clean-Room Manual & `.re*` Recipes** *(Aligned to `reCart v0.6.0–v0.7.0` + `reEngine v0.9.0–v0.11.0`)*
  - **Cornerstone Theme:** Eliminate all non-static execution fallbacks start-to-escape and ship clean-room player/modder tooling.
  - **Key Deliverables:** Reach `100%` pure-static execution (`0` JIT/interpreter dispatches) across Building 1–3 keycards, boss encounters, and countdown escape; ship bundled clean-room Game Manual, Tactical Tracker (`tracker.layout.json`), `assets.catalog.json`, deterministic `hd_recipe.json` & `.reSub` subtitle recipe support, `.re*` hot-reload, Research RAM/tile watches, opt-in Release Runtime API, Clean-Capture mode, and Add-to-Steam support.

- **`v1.0.0` — Going Gold (`win-x64` General Availability)**
  - **Cornerstone Theme:** Complete full end-to-end automated and human certification as Proving Ground #1 for `reCart v1.0.0`.
  - **Key Deliverables:** Pass the `10`-fixture multi-zone automated suite across all `4` Windows backends (`0` errors), complete full start-to-escape maintainer playthrough sign-off (`isHumanPlaytestSignedOff = true`), and ship the signed GA Dual-Installer + Portable release bundle.

- **`v2.0.0–v5.0.0` — Post-Gold Major Horizons**
  - **`v2.0.0` (Cross-Platform & Unified Hub):** 10-platform portability (Linux, macOS `MoltenVK`, Steam Deck, Mobile `W^X`, WebAssembly OPFS, consoles), SDL3 Game Hub integration, Quick-Resume, first-party local achievements (`achievements.recomp.json`, zero external achievement network calls), and opt-in Discord Rich Presence.
  - **`v3.0.0` (Replayability & Creator Suite):** Rewind ring buffer, customizable replay clips, `.reTas` movie tooling, cheats, native Speedrun Timer (`IGT`/`RTA`), Photo Mode, and optional Host Frame Generation.
  - **`v4.0.0` (Remix Engine):** Soft ROM patching (`IPS`/`BPS`/`UPS`/`xdelta`), Native Randomizer (`randomizerSeed`, spoiler log, tracker link), and advanced `.reMod` scripting hooks.
  - **`v5.0.0` (Connected Summit):** Deterministic LAN/online Rollback Netplay and Replay Theatre.

## 4. Completed Milestones

| Version | Date | Headline Achievement | Reference |
| :--- | :--- | :--- | :--- |
| `v0.1.0` | `2026-11-23` | Shipped clean-room `499`-seed + `$C6B7` jump-table `aot-recipe.json`, 2-member `.recomp` cartridge (`9,167 B`), `< 2 MB` `IronFrame-OuterFortress-Cart-01.exe` Launcher (`LauncherMediaDiscovery` `.nes`/`.prg`/`.zip`/`.7z` + Clean-Room Media Gate), instant-window async AOT + `0 px` jitter HUD + persisted `F1` settings (`reCart v0.1.3` + `reEngine v0.6.2`), coded `DualSetup8` Installer (`audit_installer.ps1` `0` findings), `50` zero-asset unit tests (`/warnaserror`), Stage 2 4-drive Sandbox E2E (`[S2-00]`..`[S2-09]`, WAV `peakPcm=16286`, persisted `F1` relaunch, standalone raw-ROM guard), and `20,002`-step lockstep (`mismatchedSteps=0`). | [CHANGELOG.md](../../CHANGELOG.md) |
| `v0.1.0-scope` | `2026-11-23` | Authored project charter (`Dev/docs/CHARTER.md`), adopted coded package naming (`ironframe-outerfortress-cart-01`), aligned milestones onto `reCart` + `reEngine` + `Foundation`, and enforced clean-room public standards. | [CHANGELOG.md](../../CHANGELOG.md) |

## 5. Icebox

- **Home-Computer Edition Comparative Notes:** Optional read-only architectural comparison notes belong in the upstream research repository, never inside this recompilation cartridge module.
- **Zero-Emulation Standalone Native Port:** Any future engine-independent native port or rewrite lives strictly in a separate repository outside this recompilation module.
