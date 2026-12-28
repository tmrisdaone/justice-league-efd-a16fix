# Justice League:EFD 1.0.2 — agmod mod APK with Android 14–17 compatibility fixes

Download the APK from the [v1.0.2-a16fix release](../../releases/tag/v1.0.2-a16fix).
The required OBB (`main.10.com.cjenm.justiceleague_google.obb`) is attached to
the same release.

Unofficial compatibility rebuild of the **Justice League:EFD 1.0.2** agmod
APK + OBB (source: [agmod.org](https://agmod.org/justice-leagueefd-v1-0-2-mod-apk-obb/)).
Built for 32-bit-capable Android devices on Android 14–17; intended target:
Samsung Galaxy A16 5G (SM-A166M).

- Source: https://agmod.org/justice-leagueefd-v1-0-2-mod-apk-obb/
- Package `com.cjenm.justiceleague_google`, version 1.0.2 (12), minSdk 9, targetSdk 15
- Engine: Unity 3.5.6f4 (Mono backend), GLES 2.0, `armeabi-v7a` only (32-bit ARM)
- Output: `JusticeLeagueEFD-v1.0.2-mod-a16fix.apk` — 52,508,619 bytes
- SHA-256: `56b46e26de4a1a59ece130e699d773969a9c9e25c1f4fdc4710224255ffe70b1`
- **Also required (release asset):** the separate OBB
  `main.10.com.cjenm.justiceleague_google.obb` — 137,342,191 bytes, SHA-256
  `104c78fe55079179688a6491805ca9de9e2a6774ab54275eb51e80645e553249`

## Why the old launch failed (and what this build fixes)

On Android 11+ the game could not create its own
`/storage/emulated/0/Android/data/com.cjenm.justiceleague_google` directory with
`File.mkdirs()`, so OBB extraction failed for every file with
`open failed: ENOENT` and the game stopped at the Cancel button. The build adds
one synchronous `getExternalFilesDir(null)` call in
`MobicleUnityPlayerActivity.onCreate` so the platform creates the app's
`Android/data/<pkg>/files` directory (and its parent) before extraction starts.

The APK also loads its real Unity/Mono engines from `assets/` through legacy
proxy-loader stubs (`lib/armeabi-v7a/libunity.so` and `libmono.so`) that embed
an old AOSP linker. Two loader bugs are fixed in the stubs:

- reservation size uses `round_up(max_end)` instead of `max_end - min_vaddr`
  (`rsb r1,r4,r1` → `mov r1,r1`; no-op for these engines whose `p_vaddr` starts
  at 0, but keeps the loader safe);
- Android 10+ `STT_GNU_IFUNC` symbols (`memcpy`, `memset`, etc.) are resolved by
  a 52-byte ARM shim in unused executable rodata, calling the resolver with
  `hwcap=0`.

## What was patched

- `classes.dex`: insert `getExternalFilesDir(null);` after
  `super.onCreate(savedInstanceState)` in `MobicleUnityPlayerActivity.onCreate`.
- `lib/armeabi-v7a/libunity.so` and `lib/armeabi-v7a/libmono.so`: reservation
  size fix + IFUNC resolver shim. The source stubs already had the unsigned
  `mmap`/`mprotect` checks, so those were not changed.
- `AndroidManifest.xml`: **unchanged** (targetSdk stays 15 deliberately — the
  engines and stubs carry text relocations and need the legacy loader rules).
- Everything else (1,378 entries, including `Assembly-CSharp.dll`, the real
  engines in `assets/` and resources) is byte-identical to the source mod APK;
  entry order, timestamps, attributes and compression modes are preserved. Old
  `META-INF/*` dropped; re-signed (v1/v2/v3, debug key) and zipaligned.
- Patched hashes: dex `fb6ae6f4a096760ba760b84f16ee4abea4c2400c704b29fcdd1ae3fd45c16574`,
  libunity `db61926b28aa0ae267dd6aa1e55ac973fa0f432bcc4076599794408962a9abfa`,
  libmono `27f41e86637abe41536f373fc916aefe782b9fefab4c727b3f2de684c7cdb5e9`.

Full crash evidence, patch offsets, verification and troubleshooting: see
**ANALYSIS.md** in the release assets.

## Install

Requires a 32-bit-capable phone (`getprop ro.product.cpu.abilist32` must
contain `armeabi-v7a`; Galaxy A16 5G qualifies). Not for 64-bit-only phones
(Pixel 7+, Galaxy S24+). Also requires the separate OBB file — the APK alone
will not run.

Because targetSdk is 15, Android 14+ blocks normal installs
(`INSTALL_FAILED_DEPRECATED_SDK_VERSION`). Use one of the routes below.

**With adb:**

```bash
adb uninstall com.cjenm.justiceleague_google   # old copy has a different signature
adb install --bypass-low-target-sdk-block "JusticeLeagueEFD-v1.0.2-mod-a16fix.apk"

# OBB: exact filename, 137,342,191 bytes
adb shell mkdir -p /sdcard/Android/obb/com.cjenm.justiceleague_google
adb push main.10.com.cjenm.justiceleague_google.obb \
  /sdcard/Android/obb/com.cjenm.justiceleague_google/
```

**Without a computer (Shizuku route):**

1. Copy the APK and OBB to the phone.
2. Install **Shizuku** and start it via Developer options → Wireless debugging.
3. Install **Install with Options** (github.com/zacharee/InstallWithOptions),
   grant Shizuku access, select the APK, enable **Bypass Low Target SDK Block**,
   and install.
4. Put `main.10.com.cjenm.justiceleague_google.obb` in
   `Android/obb/com.cjenm.justiceleague_google/` using a file manager that can
   write to `Android/obb` (Android 11+ restricts this; adb is more reliable).

Notes:

- Uninstall any existing install first (different signing key; app data erased).
- On first launch the game extracts the OBB (~137 MB of files) into
  `/storage/emulated/0/Android/data/com.cjenm.justiceleague_google/AssetBundles/`.
  Wait for progress to finish; the button changes to **OK** — tap it to start
  Unity. Later launches skip extraction via `done.txt`.
- Disable Samsung Auto Blocker if sideloading is blocked (Settings → Security
  and privacy → Auto Blocker).
- Expect a one-time "built for an older version of Android" warning (targetSdk
  15); tap through it.
- Expected success logcat: `V LVLDownloader: File is Present`, `start CRC check`,
  and `D/proxy: Added shared lib /assets/libs/armeabi-v7a/libmono.so ...` /
  `...libunity.so ...`, with no `FileNotFoundException ... ENOENT`,
  `no vspace available`, or `SIGSEGV`.

## Checksums

- Source mod APK: `e19454c2fef9aa8ee17659ffe1f939218365901ae39bc87b25aa943d353c3414`
- Source OBB: `104c78fe55079179688a6491805ca9de9e2a6774ab54275eb51e80645e553249`
- This build (`a16fix`): `56b46e26de4a1a59ece130e699d773969a9c9e25c1f4fdc4710224255ffe70b1`

## Notes

- Not tested on physical hardware by the builder; verified statically (hash,
  zip diff, manifest/dex/smali re-decode, ARM disassembly, zipalign + v1/v2/v3
  signature verification, deterministic rebuild). If it still fails, capture
  `adb logcat -b crash -d` plus the full logcat around launch, the OBB file size,
  `getprop ro.product.cpu.abilist32` and `getconf PAGE_SIZE`.
- Original game © DC Comics / Warner Bros. Entertainment Inc. (published by
  CJ E&M Netmarble); source mod APK/OBB from agmod.org. Unofficial preservation
  build only.
