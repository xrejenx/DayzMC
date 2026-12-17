# Java on Mobile — Implementation Plan

- **Date:** 2026-12-17
- **Status:** not started — tracked in [STATUS.md](STATUS.md)
- **Applies to:** the DayzMC launcher family — desktop `dayzmc-launcher` (Rust/GPUI, mirrored under [`../../../source`](../../../source)), the Android port Astral-droid ([`../../../android`](../../../android)), AetherLauncher
- **Companion track:** the Rust engine on Android ships separately via Horizon (`Android/Horizon/`, `horizon-android-build`); this plan is the **Java engine** counterpart

## Goal

Run Minecraft: Java Edition **on-device from the Android launcher**. Today the port manages instances — create, import, Modrinth/CurseForge install — but stops at the door: no version-manifest download, no install pipeline, no game launch. The Android port's own README calls it out: *"Java engine needs a runtime strategy on Android, e.g. PojavLauncher-style JRE"*. This plan closes that gap PojavLauncher-style — a bundled arm64 JRE, a JNI JVM loader, a GLes3 render bridge and a touch input layer — so an instance created on a phone actually boots and plays.

iOS stays a later milestone (a JVM on iOS needs a different strategy entirely); everything here is Android-first.

## Prior art

| Launcher | What we take |
| :--- | :--- |
| [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher) | JNI bridge into a cross-compiled JVM (`dlopen("libjvm.so")` + `JNI_CreateJavaVM`), JRE management under an app-private `libexec` directory, touch `InputManager` with virtual controls |
| [Fold Craft Launcher](https://github.com/FCL-Team/FoldCraftLauncher) (FCL) | Multiple runtimes installed inside app-private storage (no `/sdcard` permission games), Termux-compatible environment layer |

## Architecture

The Java engine grows a `mobile` sibling next to the existing desktop runtime:

```
Astral-Ports
└── engine/
    └── java/
        ├── desktop/      # existing Java runtime (system-JVM detection, desktop paths)
        └── mobile/       # new — Android-first
            ├── android/  # NDK JVM loader: dlopen libjvm.so, JNI_CreateJavaVM, argv assembly
            ├── runtime/  # JRE package manager: download / verify / select bundled OpenJDK (arm64)
            ├── input/    # touch mapping layer: virtual cursor, on-screen controls, gamepad
            └── render/   # lwjgl-gl → GLes3 bridge on a shared GL context
```

Mapping into this repository:

- `engine/java/desktop/` stays conceptual — the desktop flow lives in the upstream Rust launcher, mirrored under `Android/DayzMC/source/src/launcher/java/` for parity (same `instance.json`, same catalog cache formats). It is not compiled on Android.
- `engine/java/mobile/android/` and `engine/java/mobile/render/` are NDK-cross-compiled native code, built by CI (Phase 1) and bound into the app through a thin Kotlin `JvmLoader` facade.
- `engine/java/mobile/runtime/` and `engine/java/mobile/input/` land as Kotlin packages under `org.astralorg.dayzmc.engine.java.*`, wired into the existing Compose UI (`ui/java/*`) and data layer (`data/LauncherPaths.kt`).
- Runtimes install to `dayz-mc/launcher/java/runtimes/<id>/` inside app-private storage; per-instance JVM args record into the existing `instance.json`.

## Implementation phases

| # | Phase | Scope | Exit criteria |
| :--- | :--- | :--- | :--- |
| 0 | Scaffold | `engine/java/mobile` module structure, this plan folder, `launcher.conf` feature flag | structure merged, flag default-off |
| 1 | Android cross-compile CI | NDK toolchain builds the mobile engine for `arm64-v8a` on GitHub Actions | CI green on `engine/**`, artifacts attached |
| 2 | JNI JVM loading | bundled OpenJDK arm64 boots through `JNI_CreateJavaVM` | on-device JVM answers the `java -version` equivalent |
| 3 | Touch input layer | touch events map to MC controls — virtual cursor, on-screen buttons, gamepad | playable interaction in a test world |
| 4 | Theme: blue → purple | `java/login` theme re-accent | login screen on the new palette, contrast pass done |
| 5 | Offline mode home screen | offline profile lands on a working Home and launches offline singleplayer | end-to-end offline world launch |

### Phase 4 detail — blue → purple

The `java/login` accent moves from the blue-leaning Fluent purple `#5B5FC7` to a true violet `#8B5CF6`. The desktop `ui/screens/login/*` constants and the Android `ui/theme/Theme.kt` change together so both sides stay 1:1 — the same rule that ported all 22 color constants verbatim.

## Mobile QoL bar

- **48dp minimum tap targets** wherever the desktop uses 32px hit areas.
- **Offline-mode toggle** gets a proper contrast treatment (legible on the M3 dark palette).
- **Auto-detect system Java stays desktop-only** — Android has no system JVM; the bundled runtime always wins there.

## Commit convention

`Nightly dd.mm.yy/count`, per calendar day — this plan lands as `Nightly 17.12.26/13`. Intra-nightly follow-ups suffix with `-` (`17.12.26/13-1`), matching the convention already used across this repo and upstream.

## Risks

| Risk | Mitigation |
| :--- | :--- |
| GPUI has no stable mobile port | Already sidestepped — Astral-droid's UI is native Compose M3 and the game renders through the GLes3 bridge, not GPUI. If a GPUI mobile surface is ever attempted, the fallback backend is wgpu |
| Scoped-storage friction | Everything stays under `context.filesDir/dayz-mc/` (FCL-style); SAF tree URIs for imports. Public `Android/data` (`/storage/emulated/0/Android/data/…`) is only a fallback if users need file-manager access to instances |
| JVM compatibility variance | Bundle pinned OpenJDK arm64 builds, SHA-256-verified at install; never rely on a "system" JVM on Android |

## Quality bar

- Boots on **Android 12+** (runtime test floor; the app itself keeps `minSdk 26`).
- **Offline singleplayer playable end-to-end**: offline profile → create instance → launch → world loads.
- **48dp touch-target compliance** across the whole Java client.

## Out of scope (for now)

- iOS support — revisit once Android ships.
- Rust engine on Android — Horizon track (`Android/Horizon/`).
- Mod-loader-specific UX — Fabric/Forge/Quilt flow through the same pipeline; no special screens yet.
