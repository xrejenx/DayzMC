# DazyMC Documentation

Internal reference docs for the DazyMC launcher.

## Index

- [`logging/LOG_LEVELS.md`](logging/LOG_LEVELS.md) — structured log format & `DAYZ_MC_LOG` tags
- [`data/DATA_FOLDER.md`](data/DATA_FOLDER.md) — `dayz-mc/` directory layout, `launcher.conf`, `Users/*.json`
- [`routing/STARTUP_FLOW.md`](routing/STARTUP_FLOW.md) — Login → Engine Select → Dashboard startup routing

## Plans

- [`plans/2026-12-17-java-on-mobile/`](plans/2026-12-17-java-on-mobile/README.md) — run Minecraft: Java Edition on-device on Android (bundled JRE, JNI loader, touch input, GLes3 bridge)

## Conventions

- Logs use `[HH:MM:SS] [LEVEL] [module] : message` format.
- All persistent data lives under the platform `dayz-mc` data folder.
- Startup routing is controlled by `launcher.conf` flags.
