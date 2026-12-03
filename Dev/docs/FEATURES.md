# Features — IronFrame OuterFortress (Cart) 01 (`IronFrame-OuterFortress-Cart-01`)

Capability matrix and implementation status for `ironframe-outerfortress-cart-01` (`reCart v0.1.3`, `reEngine v0.6.2`, `Foundation v0.5.5`). For milestone sequencing, see [ROADMAP.md](ROADMAP.md) and [CHARTER.md](CHARTER.md).

## Feature Summary

| Feature | Status | Target | Primary Component | What It Does |
| :--- | :--- | :---: | :--- | :--- |
| **Clean-Room Lift Recipe & Seed Generator** | `Live` | `v0.1.0` | `IronFrameCart01.RecipeGen` | Generates clean-room `aot-recipe.json` entry seeds (`499` functions across `8` banks, `37` entries, `jumpTables: ["0xC6B7"]`, `17` `$C932..$C958`/`$FFD0..$FFD7` trampolines, `0` hardcoded retail ROM addresses) from read-only oracle schemas. |
| **2-Member `.recomp` Cartridge & Instant-Window Async AOT** | `Live` | `v0.1.0` | `IronFrameCart01.Module` | Packages zero-binary `[module.recomp.json, aot-recipe.json]` archives (`9,167 B`, `0` `.dll`, `0` `*.g.cs`, `0` retail bytes) compiled asynchronously behind a live AOT overlay into `<dataDir>\cache\` via `reCart v0.1.3` (`$C6B7` inline jump-table lifting across fixed/switchable banks). |
| **Multi-Format BYO Validator (`.nes`/`.prg`/`.zip`/`.7z`)** | `Live` | `v0.1.0` | `IronFrameCart01.Module` | Verifies player-supplied `.nes` (`131,088` B), headerless `.prg` (`131,072` B), `.zip`, or `.7z` dumps in `data\rom\` with SHA-256 checks (`MediaContainerExtractor` + bundled `tools\7z.*`) and 3-part remediation guidance. |
| **Clean-Root Launcher, Media Gate & Persistence (`< 2 MB`)** | `Live` | `v0.1.0` | `IronFrame-OuterFortress-Cart-01.exe` (`LauncherMediaDiscovery`) | Single-file launcher (`1,032,184 B`, `AllowAutoStart = false`) resolving compatible `reCart v0.1.3+` / `reEngine v0.6.2+`, running pre-flight `data\rom\` `.nes`/`.prg`/`.zip`/`.7z` + suite discovery or `--preload-media` Clean-Room Media Gate routing (`0 px` jitter `F3` HUD, `F1` persisted Video/Audio settings, standalone raw-ROM `.recomp` guidance). |
| **Dual-Setup Installer (`DualSetup8`)** | `Live` | `v0.1.0` | `IronFrame-OuterFortress-Cart-01-{Setup,Offline-Setup}` | Signed Online Setup (with adjacent/`--offline-bundle` verification), Offline Setup (`reEngine` + `reCart` non-nested suite bootstrapper), and Portable ZIP preserving `data\rom\`, `data\config\settings*.json`, and saves under coded `StreamItAll\reEngine\games\IronFrame-OuterFortress-Cart-01\`. |
| **Multi-Scene Execution & Audio DSP Parity** | `Planned` | `v0.2.0` | `Module` + `reCart` | Certifies `5`-scene `650`-frame `2A03` lockstep, Blip-buffer `$0380` `BGM`/`SFX` channel classification, Sound Test cues, and `RCARTQS2` quick-saves. |
| **Quad-Backend Video, SubTick & Vaults** | `Planned` | `v0.3.0` | `IronFrame-OuterFortress-Cart-01` + `reEngine.Host` | Adds opt-in `ParallelCpu`/`Vulkan`/`DirectX 12` parity, `120–240 Hz` scroll smoothing, `>8`-sprite flicker toggle, Hor+ wings, Password Vault, and extended overlays. |
| **100% Pure-Static Endgame, Manual & `.re*` Packs** | `Planned` | `v0.4.0` | `Module` + `reCart` | Achieves zero-fallback static execution through endgame, bundles clean-room Manual + Tactical Tracker, `hd_recipe.json`/`.reSub` support, and Research tools. |
| **Going Gold Certification (`win-x64`)** | `Planned` | `v1.0.0` | Full Release Suite | Completes `10`-fixture automated parity and full start-to-escape human playthrough sign-off across all four production render backends. |
| **Multi-Platform, Creator, Remix & Netplay** | `Planned` | `v2.0.0`–`v5.0.0` | Ecosystem Horizons | Scales to 10-platform portability + local achievements (`v2.0`), `.reTas`/Rewind/Speedrun (`v3.0`), soft-patching/Randomizer (`v4.0`), and Rollback Netplay (`v5.0`). |

## Capability Details (`v0.1.0` Baseline)

### Clean-Room Lift Recipes & 2-Member Cartridge Module
- **What it does:** Translates read-only decompilation metadata (`499` function seeds across `8` `UNROM` banks, `jumpTables: ["0xC6B7"]` with `0` hardcoded retail ROM addresses, `$C932..$C958` & `$FFD0..$FFD7` trampolines, and `$0200`/`$0300`/`$0380` memory watches) into a deterministic `9,167 B` 2-member `.recomp` package compiled asynchronously into `<dataDir>\cache\` by `reCart v0.1.3`'s `ColdAotCacheCompiler` + `LifterJumpTableScanner` (lifting `$C2BD -> JSR $C6B7 -> $C2C6/$C2F5` cleanly from user media).
- **Component:** `IronFrameCart01.RecipeGen` + `IronFrameCart01.Module`
- **Verification:** `RecipeGenTests`, `Cart01ModuleAndPackTests`, & `PrelaunchRegressionTests` (deterministic 499-seed emission, clean-room `$C6B7` inline jump-table lifting, read-only SoA `$0200/$0300/$0380` watch sampling, 2-member archive & local AOT compile round-trip, `20,002`-step differential lockstep `mismatchedSteps=0`, zero retail asset leaks)

### Multi-Format BYO Cartridge Verification (`NES-ME-USA`)
- **What it does:** Checks player-supplied dumps in `data\rom\` (`.nes`, headerless `.prg`, `.zip`, and `.7z` via `MediaContainerExtractor` + bundled `tools\7z.*` with ephemeral temp cleanup) against both `131,088`-byte headered `.nes` and `131,072`-byte headerless `.prg` SHA-256 checksums (`CartPrgHeaderSynthesizer` in-memory wrapping), failing closed on corruption and emitting 3-part remediation guidance when missing.
- **Component:** `IronFrameCart01.Module` (`ByoRomValidator`, `Cart01Constants`)
- **Verification:** Synthetic `.nes`/`.prg`/`.7z` validation, corrupt archive warning/cleanup paths, missing-ROM graceful diagnostics

### Clean-Root Launcher, Pre-Flight `.7z` Discovery & `DualSetup8` Installer
- **What it does:** Resolves compatible `reCart v0.1.3+` / `reEngine v0.6.2+` (deterministic precedence: `--reengine-dir` -> `--suite-dir` -> bundled -> persisted/registry), executes pre-flight BYO ROM discovery via [`LauncherMediaDiscovery`](../src/IronFrameCart01.Launcher/LauncherMediaDiscovery.cs) (scanning `<dataDir>\rom\` and SHA-256-matched suite trees across `.nes`, `.prg`, `.zip`, and `.7z` using `ResolveSevenZipOverridePath` + `MediaContainerExtractor`, or passing `--preload-media` to open the Clean-Room Media Gate when absent), opens the SDL3 window immediately with live AOT compile overlay progress, `0 px` jitter `F3` HUD, persisted `F1` Video/Audio settings (`HostSettingsStore`), and reliable menu input, enforces `APP_ISOLATED_TEST=1` & 4-drive sandbox containment, seeds split-domain `settings*.json` files once without overwriting user preferences, enforces Release `--automation-port` `ExitCode = 2`, installs into coded `StreamItAll\reEngine\games\IronFrame-OuterFortress-Cart-01\` without double `reEngine` nesting, auto-discovers verified adjacent `Portable.zip` bundles for Online Setup, and preserves `data\rom\` and settings with `AllowAutoStart = false`.
- **Component:** `IronFrameCart01.Launcher` (`LauncherMediaDiscovery`) + `IronFrameCart01.Installer`
- **Verification:** `LauncherContainmentAndPrecedenceTests`, `InstallerPillar4AndOnlineHttpTests`, & `PrelaunchRegressionTests` (`50/50` total unit tests, `/warnaserror`; `audit_installer.ps1` `Passed: True, FindingCount: 0`), plus Stage 2 4-drive Sandbox E2E (`[S2-00]`..`[S2-09]`: Offline `Full` & Online Wizard UI automation, adjacent Portable auto-discovery, clean default install, `[S2-06]` Missing-ROM Media Gate `2.68s` + Demo Cart + corrupt `.7z` warning, `[S2-07]` Cold `.7z` AOT boot `4.21s` + `.zip`/`.prg`/`.nes` format matrix + `Enter` gameplay progression past title screen + `F3` HUD `w=623px` `0 px` jitter + WAV `peakPcm=16286` + `F5`/`F9` save, `[S2-08]` persisted `F1` `Scale=4x`/`VSync=true`/`Master Volume 70%` across quit/relaunch, `[S2-09]` standalone raw-ROM `.recomp` guard `2.18s`, HTTP `200`/`404`/tamper checks, silent upgrade preservation)

---

## Master Recomp Parity (`REC-01`–`REC-48`) vs. `HMBackToNature-Recomp` (`v0.5.0`)

> **Parity Delta Summary (`v0.1.0` vs. `v0.5.0`):** `MetalGearRecomp` (`v0.1.0`, `reCart v0.1.3`) has cleared the clean-room `.recomp` cartridge, BYO media gate, local AOT cache, `20,002`-step single-scene lockstep, `F3` HUD, and `DualSetup8` installer baseline (`REC-01`, `REC-23`, partial `REC-03`/`07`/`08`/`10`/`14`/`15`/`18`/`26`/`28`). Compared with `HMBackToNature-Recomp` (`v0.5.0`, `reSlate v0.4.0`), the primary gaps are **`v0.2.0` multi-scene lockstep & audio DSP (`MG-301`, blocked on `reCart v0.2.0`–`v0.3.0`)**, **`v0.3.0` quad-backend + `SubTick` + Vaults (`MG-302`)**, and **`v0.4.0` `100%` pure-static execution (`MG-303`)**.

| ID | Feature | Primary Owner | Min Gate | `MetalGearRecomp` (`v0.1.0`) | `HMBackToNature` (`v0.5.0`) |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **`REC-01`** | Clean-Room BYO `data\rom\` + Suite Discovery | `reEngine.Core` | `v1.0.0` | `Live` (`v0.1.0`) | `Live` (`v0.1.0`) |
| **`REC-02`** | Unified Multi-Disc Virtual Volume (`0` swaps) | `re<Platform>` | `v1.0.0` | `N/A` (Single Cart) | `N/A` (`A_FILE` Partitions `v0.1.1`) |
| **`REC-03`** | Local AOT Cache & `R3` Pure Static | `re<Platform>` | `v1.0.0` | `Partial` (AOT Cache `v0.1.0`; `R3` `v0.4.0`) | `Live` (`14/14` Pure Static `v0.5.0`) |
| **`REC-04`** | Toggleable JIT & Standalone Raw-Media Boot | `re<Platform>` | `v1.0.0` | `Planned` (`v0.2.0`–`v0.4.0`; Guard `v0.1.0`) | `Live` (`v0.3.0`–`v0.5.0`) |
| **`REC-05`** | Load Entire Media into RAM | `reEngine.Core` | `v1.0.0` | `Planned` (`v0.2.0`) | `Live` (`v0.3.0`) |
| **`REC-06`** | Fast Boot & Safe-Mode Crash Recovery | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.3.0`) | `Live` (`v0.3.0`) |
| **`REC-07`** | 4 Windows Presenters (`GL`/`VK`/`DX12`/`ParallelCpu`) + `SW` | `reEngine.Host` | `v1.0.0` | `Partial` (`GL`/`SW` `v0.1.0`; `VK`/`DX12`/`ParallelCpu` `v0.3.0`) | `Partial` (`GL`/`VK`/`ParallelCpu`/`SW` `v0.4.0`) |
| **`REC-08`** | Windowed/Borderless/Exclusive + Monitor Picker + BG FPS | `reEngine.Host` | `v1.0.0` | `Partial` (Windowed/Fullscreen `v0.1.0`; Picker `v0.3.0`) | `Live` (`v0.3.0`–`v0.5.0`) |
| **`REC-09`** | Late-Latch Input Pacing + VRR (No Run-Ahead) | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.3.0`) | `Live` (`v0.3.2`–`v0.4.0`) |
| **`REC-10`** | Aspect Modes (`nativePar`–`21:9`) + `overscanCropPx` | `reEngine.Host` | `v1.0.0` | `Partial` (Aspect `v0.1.0`; Overscan/Hor+ `v0.3.0`) | `Live` (`16:9`/`21:9` `v0.4.0`; Overscan `v0.5.0`) |
| **`REC-11`** | 24-Bit Color, Dithering, Filters & HUD Anchoring | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.3.0`) | `Partial` (`4:3` HUD Anchor `v0.4.0`) |
| **`REC-12`** | Sub-Tick `60–240+ Hz` Interpolation | `re<Platform>` | `v1.0.0` | `Planned` (`v0.3.0`) | `Live` (`60–240+ Hz` `v0.4.0`) |
| **`REC-13`** | Screenshots (`F12` + Menu, Native vs Filtered) | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.3.0`) | `Live` (`v0.3.0`) |
| **`REC-14`** | Dedicated Audio Menu, Driver Pin & Device Picker | `reEngine.Host` | `v1.0.0` | `Partial` (`F1` Audio `v0.1.0`; Driver Pin `v0.2.0`) | `Live` (`--audio-driver` `v0.5.0`) |
| **`REC-15`** | Master + Category Sliders (`bgm`/`sfx`/`voice`), Mute on Focus Loss | `reEngine.Host` | `v1.0.0` | `Partial` (Master `v0.1.0`; `$0380` Split `v0.2.0`) | `Live` (`--cdda-volume` `v0.5.0`) |
| **`REC-16`** | Optional Low-Pass & High-Pass Audio Filters | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.2.0`) | `Planned` (`v1.0.0`) |
| **`REC-17`** | Audio-Rate Lock, Fast Data Load & Sound Test / Jukebox | `re<Platform>` | `v1.0.0` | `Planned` (`v0.2.0`) | `Live` (`60 Hz` SPU Lock `v0.3.2`) |
| **`REC-18`** | Std 33 3-Tier Input + Deadzones, Curves, Hold/Toggle, Turbo & Gyro | `reEngine.Host` | `v1.0.0` | `Partial` (KBM/Menu `v0.1.0`; 10-Rail `v0.3.0`) | `Live` (`360°` Deadzone + Rumble `v0.5.0`) |
| **`REC-19`** | Dynamic Device-Matching Prompts (`promptGlyphMode`) | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.3.0`) | `Planned` (`v1.0.0`) |
| **`REC-20`** | Pause on Focus Loss & Keep Controller on Focus Loss | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.3.0`) | `Planned` (`v1.0.0`) |
| **`REC-21`** | Accessibility (`uiTextScale`, Fast Text, Flash/Shake, Colorblind) | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.3.0`) | `Planned` (`v1.0.0`) |
| **`REC-22`** | Clean-Room Subtitle Stack (`subtitle_recipe.json`, `.reSub`) | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.4.0`) | `Planned` (`v1.0.0`) |
| **`REC-23`** | Single-Host Overlay UI, Controller Menu + Quit, Media Gate & `F3` HUD | `reEngine.Host` | `v1.0.0` | `Live` (`v0.1.0`) | `Live` (`v0.3.0`–`v0.5.0`) |
| **`REC-24`** | Self-Made Clean-Room Bundled Game Manual | `<Game>Recomp` | `v1.0.0` | `Planned` (`v0.4.0`) | `Planned` (`v1.0.0`) |
| **`REC-25`** | Customizable Per-Game & Generic Notebook / Tracker | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.4.0` — `tracker.layout.json`) | `Planned` (`v1.0.0`) |
| **`REC-26`** | Isolated Saves, Profiles, Save Vault + Backups, `.reSave` | `reEngine.Host` | `v1.0.0` | `Partial` (Isolated Saves `v0.1.0`; Vault `v0.3.0`) | `Live` (Isolated `.mcr`/`.rst` `v0.5.0`) |
| **`REC-27`** | Password Vault (Save, Categorize & 1-Click Inject) | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.3.0`) | `N/A` (No Password System) |
| **`REC-28`** | VBlank-Safe `F5`/`F9` Quick-Saves + 1-Step Undo | `re<Platform>` | `v1.0.0` | `Partial` (`F5`/`F9` `v0.1.0`; `RCARTQS2`/Undo `v0.2.0`–`v0.3.0`) | `Live` (`F5`/`F9` VRAM Sync `v0.3.3`) |
| **`REC-29`** | Fast-Forward & Cutscene/Intro Skip | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.3.0`) | `Live` (`F6`/`F7` `v0.4.0`) |
| **`REC-30`** | Canonical `assets.catalog.json` + Asset Dumper Wizard | `<Game>Recomp` | `v1.0.0` | `Planned` (`v0.4.0`) | `Planned` (`v1.0.0`) |
| **`REC-31`** | Unified `.re*` Packs + Loose Folders + Hot-Reload | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.4.0`) | `Partial` (`hdpacks\` `v0.4.0`) |
| **`REC-32`** | Deterministic `hd_recipe.json` & Modder Docs | `reEngine.Core` | `v1.0.0` | `Planned` (`v0.4.0`) | `Planned` (`v1.0.0`) |
| **`REC-33`** | Built-In Research Tools (RAM/VRAM/Tiles/Audio/Profiler) | `re<Platform>` | `v1.0.0` | `Planned` (`v0.4.0` — `ICartResearchInspector`) | `Partial` (VRAM/Audio Inspectors `v0.2.0`) |
| **`REC-34`** | Opt-In Release Runtime API + Clean-Capture Mode | `reEngine.Host` | `v1.0.0` | `Planned` (`v0.4.0`) | `Planned` (`v1.0.0`) |
| **`REC-35`** | 1-Click "Add Game to Steam" + Playtime & Stats | `reEngine` | `v1.0.0` | `Planned` (`v0.4.0`) | `Planned` (`v1.0.0`) |
| **`REC-36`** | 10-Platform `hostRid` Support | `reEngine` + `re*` | `v2.0.0` | `Planned` (`v2.0.0`) | `Planned` (`v2.0.0`) |
| **`REC-37`** | Cross-Platform SDL3 `reEngine` Game Hub | `reEngine.App` | `v2.0.0` | `Planned` (`v2.0.0`) | `Planned` (`v2.0.0`) |
| **`REC-38`** | Quick-Resume, Local Achievements & Clean-Room Pack Feed | `reEngine` | `v2.0.0` | `Planned` (`v2.0.0`) | `Planned` (`v2.0.0`) |
| **`REC-39`** | Opt-In Local Discord Rich Presence (OFF by default) | `reEngine.Host` | `v2.0.0` | `Planned` (`v2.0.0`) | `Planned` (`v2.0.0`) |
| **`REC-40`** | Photo Mode / Free-Cam & Optional Host Frame Gen | `reEngine.Host` | `v3.0.0` | `Planned` (`v3.0.0`) | `Planned` (`v3.0.0`) |
| **`REC-41`** | Rewind State Ring Buffer | `re<Platform>` | `v3.0.0` | `Planned` (`v3.0.0`) | `Planned` (`v3.0.0`) |
| **`REC-42`** | Customizable Replay Clip Buffer (`clipBufferSeconds`) | `reEngine.Host` | `v3.0.0` | `Planned` (`v3.0.0`) | `Planned` (`v3.0.0`) |
| **`REC-43`** | Cheat Support, Native Speedrun Timer & Challenges | `reEngine.Host` | `v3.0.0` | `Planned` (`v3.0.0`) | `Planned` (`v3.0.0`) |
| **`REC-44`** | TAS Tooling (`.reTas` Movies, Frame Advance, Slow-Mo) | `reEngine.Host` | `v3.0.0` | `Planned` (`v3.0.0`) | `Planned` (`v3.0.0`) |
| **`REC-45`** | Soft ROM/Disc Patching (`IPS`/`BPS`/`UPS`/`xdelta`) | `re<Platform>` | `v4.0.0` | `Planned` (`v4.0.0`) | `Planned` (`v4.0.0`) |
| **`REC-46`** | Advanced `.reMod` Scripting / Hook SDK | `reEngine.Host` | `v4.0.0` | `Planned` (`v4.0.0`) | `Planned` (`v4.0.0`) |
| **`REC-47`** | Native Randomizer Framework (`randomizerSeed`, Spoiler, Tracker) | `<Game>Recomp` | `v4.0.0` | `Planned` (`v4.0.0`) | `Planned` (`v4.0.0`) |
| **`REC-48`** | Built-In LAN & Online Rollback Netplay + Co-op Hooks | `reEngine.Host` | `v5.0.0` | `Planned` (`v5.0.0`) | `Planned` (`v5.0.0`) |
