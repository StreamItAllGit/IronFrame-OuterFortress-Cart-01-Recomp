# Preservation & Port Design Document: MetalGearRecomp

- **Design Profile:** `PRESERVATION` (`RECOMP`)
- **Current Shipped Baseline:** `v0.1.0` (`Implemented`)
- **Active Target Horizon:** `v0.2.0` (`Locked for v0.2.0`)
- **Charter & Roadmap Anchors:** [CHARTER.md](CHARTER.md) · [ROADMAP.md](../../ROADMAP.md) · [ARCHITECTURE.md](ARCHITECTURE.md)

---

## 1. Product Vision & Core Capabilities

Clean-room `.NET 8.0` static recompilation cartridge module built on `reCart` and `reEngine`, preserving authentic `60.0988 Hz` gameplay with strictly opt-in modern enhancements.

### Shipped & Scoped Capability Pillars
- **Authentic `60.0988 Hz` Default with Opt-In Enhancements:** Preserves original physics, guard AI, alert timing, and collision semantics by default while unlocking opt-in modern display scaling, aspect presets, automatically persisted `F1` Video/Audio settings (`settings.json`, `settings.video.json`, `settings.audio.json`), jitter-free `F3` telemetry, reliable keyboard menu input, and future `v0.2.0+` audio/SubTick/vault milestones.
- **2-Member Clean-Room Cartridge (`.recomp`):** Packages strictly two UTF-8 JSON metadata entries (`module.recomp.json`, `aot-recipe.json`) compiled asynchronously on first launch behind an instant window and live `"Preparing Native Module..."` overlay into `<dataDir>\cache\`—zero retail ROM bytes or generated DLLs are distributed.
- **Multi-Format BYO Verification & Clean-Room Media Gate (`NES-ME-USA`):** Automatically detects and SHA-256 verifies `.nes` (`131,088` B, `SHA-256 = 79095355436222161cb3841ff9b5c7a572e77af11461935e433bd6e8dfd0f164`), headerless `.prg` (`131,072` B, `SHA-256 = f6d29afbd7ddad33672852232791a396695de2e77dccb83088a8d6b139d8c9cb`), `.zip`, and `.7z` dumps inside `data\rom\` (or sibling suite paths), and opens an interactive **Clean-Room Media Gate** (`Select Media...`, `Select .recomp Module...`, Drag & Drop, or `Launch Demo / Test Cart`) with persisted warning banners whenever `data\rom\` is empty or an archive fails validation.
- **Clean-Root `< 2 MB` Launcher & `DualSetup8` Installer:** Ships a single-file launcher plus Online Setup, Offline Setup (with bundled `reEngine` + `reCart` and `--offline-bundle`), and Portable ZIP (`AllowAutoStart = false`), preserving `data\rom\`, settings, and saves across upgrades.
- **Windows 10 / 11 (`win-x64`)**
- **.NET 8.0 Desktop Runtime** (included self-contained inside `DualSetup8` installers; SDK required for building from source)

---

## 2. Clean-Room BYO-Media Pipeline & Runtime Experience

- **BYO-Media Verification Gate:** Validates user-supplied retail media against expected SHA-256 digests locally before compiling or caching AOT modules under `<dataDir>/cache/`.
- **Shared Host Presentation:** Leverages `reEngine.Host` and platform engine slices for low-latency native rendering, accurate audio mixing, modern controller/keyboard prompts, and non-destructive save management.
- **Purist vs. Enhanced Balance:** Preserves authentic timing and simulation behavior by default while exposing optional widescreen, display filter, and quality-of-life toggles.

---

## 3. Data, Configuration & Failure-Mode Contracts

- **Configuration Precedence:** Explicit CLI flags (`--data-dir`, `--config`, `--log-dir`, `--port`) override environment variables, which override local workspace defaults—ensuring automated tests never touch live production state.
- **Graceful Degradation:** Missing optional inputs, offline endpoints, or corrupted local cache files surface clear recovery guidance rather than silent data loss or unhandled crashes.

---

## 4. Design Change Log

- **`2026-11-30` (`v0.1.0` -> `v0.2.0`):** Synthesized baseline living design specification from shipped architecture, feature registry, and roadmap horizons.
