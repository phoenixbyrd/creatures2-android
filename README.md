> **Moved:** This project is now Zeetures on the official fork [phoenixbyrd/zeetures](https://github.com/phoenixbyrd/zeetures) (android branch). All releases are there: https://github.com/phoenixbyrd/zeetures/releases

# Creatures 2 for Android

A native Android port of **Creatures 2**, built on the
[Zeetures](https://github.com/DotairZee/zeetures) engine (a creature-mind
fork of [openc2e](https://github.com/openc2e/openc2e)) and designed
Android-first: portrait themed Play screen, fullscreen landscape game,
and a touch scheme built for a phone.

> **You need your own copy of Creatures 2.** No game data is included in
> this repository or in the APK. The app imports your GOG installer
> (Windows `.exe` or Linux `.sh`, unpacked — never executed) or a manual
> folder copy, and stores everything under `/sdcard/Creatures2/`.

## Touch controls

- **Swipe** moves the Hand/cursor; **tap** = left click;
  **double tap** = double click (kits); **long hold** = grab/pick up,
  lift to drop; **two-finger tap** = right click.
- **Translucent joystick** (bottom-left) pans/travels the map; Albia
  loops horizontally as originally coded.
- **Creature selector** (bottom-right): `< name >` cycles living
  creatures, tap the name to go to and follow it, long-hold for a
  scrollable creature list, tap the world to unfollow.
- **Hamburger** menu + **power** (save & quit) top-right, with
  **+ / − zoom** buttons under power: 25 / 50 / 75 / 100% only.
- **Kits open fullscreen** with a finger-sized X, finger-sized
  scrollbars and touch-drag scrolling; dropdowns render above kits.
- **Back** closes popup → keyboard → kit, then saves and exits.
  File > Exit works too. Android keyboard auto-raises for text fields.
- Saved worlds are listed on the Play screen — tap one to load it,
  or Continue your most recent.

## Build

Requirements: Android SDK + NDK 28, build-tools 35, JDK 17
(paths at the top of `build.sh` — adjust for your machine).

```sh
KEYSTORE_PASS=<your keystore password> ./build.sh
```

This cross-compiles the engine (CMake/NDK, SDL3) and packages a
release APK (arm64-v8a, minSdk 28, targetSdk 34) without Gradle.
If `android/creatures2.keystore` doesn't exist it is created with
`KEYSTORE_PASS`; keep your keystore safe and out of git — updates
must be signed with the same key to install over an existing install.
Output defaults to `./creatures2.apk` (override with `OUT=`).

`README-ANDROID.md` is the full development log (c2-android1 → 19).

## Credits & licence

- Engine: **Zeetures** by DotairZee, fork of **openc2e** — see
  `zeetures-src/COPYING` and `zeetures-src/AUTHORS`. The engine tree in
  `zeetures-src/` keeps its upstream licence files.
- SDL3 (bundled in the engine tree) under its own licence.
- Creatures 2 is a trademark of its respective owners; this is an
  unofficial fan port and ships no original game data or art.
