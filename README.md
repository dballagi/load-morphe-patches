# Load Patches

A focused collection of [Morphe](https://morphe.software/) patches for the BBC
News Android app and Evie Launcher. Apply individual fixes to original app
packages rather than relying on redistributed modified APKs.

## Supported apps

| App | Package | Version | Version code |
| --- | --- | --- | --- |
| BBC News | `bbc.mobile.news.ww` | **2026.10.0** | **10007113** |
| Evie Launcher | `is.shortcut` | **2.14.8** | **21408000** |

Use BBC's original, complete APKM or Evie's original APK, not a modified build.
BBC's original native architectures are retained. The BBC Hermes patches also
check the exact bundle contents: another build can be rejected even when its
displayed version matches.

**Do not force compatibility with unsupported builds.**

Evie patches require **Android 8+**. Local backup and restore, Offline mode,
and Minimal launcher require **Android 11+**; their patched APKs enforce that
minimum as well. Offline includes Optional permissions and Local backup;
Minimal includes Offline. Morphe applies these dependencies automatically.

## Available patches

Patches are grouped by app and purpose. These groups also appear as categories
in Morphe and match the source packages.

### BBC News

#### Content

| Patch | What it does |
| --- | --- |
| **Remove ads** | Removes native display ads and their layout containers, disables client-side video/audio ad tags, and collapses web-ad slots in live-reporting pages. |
| **Hide subscription prompts** | Stops the blocking Piano subscription templates from appearing, without changing subscription status or account checks. |

#### Appearance

| Patch | What it does |
| --- | --- |
| **Dark live reporting** | Makes embedded live-reporting pages follow BBC's light/dark setting, including post panels, share controls, placeholders, and pagination. |

### Evie Launcher

#### Compatibility

| Patch | What it does |
| --- | --- |
| **64-bit compatibility** | Adds matching upstream ARM64 and x86_64 native libraries, removes obsolete permission-group references, and replaces an image-cache dependency on a hidden Android interface. |

#### Backup

| Patch | What it does |
| --- | --- |
| **Local backup and restore** | Replaces the retired Google Drive integration with ZIP export/import through Android's system file picker. Requires Android 11+. Rejects invalid patch settings before restore, keeps a recovery snapshot, and prevents concurrent backup operations. |

#### Privacy

| Patch | What it does |
| --- | --- |
| **Optional permissions** | Removes blanket permission requests and unused microphone/phone-state permissions. Makes location opt-in and adds a Permissions menu with system-settings shortcuts. |
| **Offline mode** | Removes Evie's network permission and disables telemetry, crash uploads, push, ads and the online feed. Includes Optional permissions and Local backup and restore. |
| **Minimal launcher** | Removes optional permissions together with contact search/calling, badges/Gmail, wallpaper picking, lock features and other-launcher imports. Retains notification-shade gestures and Android-confirmed uninstall. Includes Offline mode. |

#### Appearance

| Patch | What it does |
| --- | --- |
| **Menu themes** | Adds Material 3-inspired styling, immediate settings-page navigation without fade gaps, a scrolling Appearance section with right-aligned System / Light / Dark selection, and a formatted About dialog in place of the broken privacy link. Uses wallpaper colours on Android 12+. |
| **Transparent system bars** | Keeps system bars transparent, removes display-cutout bands, and lets the drawer scroll beneath the navigation bar. |
| **Fix icon search** | Fixes case-sensitive icon searches and adds a full-screen Search all icon packs picker when multiple packs are installed, with results grouped by pack. |
| **Per-app icon size** | Adds a 50-125% artwork-size slider, preview and reset under App options. Labels, grid cells and touch targets are unchanged. |
| **Folder icon colour** | Adds colour, opacity and independent 50-125% size controls under Settings > Folders, with closed- and native open-folder previews over the system wallpaper. |

## Building locally

Requires Windows, JDK 21+, and an Android SDK.

- Run `.\build-patches.ps1 -JavaHome $env:JAVA_HOME`.
- Add `-RunTests` to validate the patches against the original APKs at
  `apks\bbcnews\base.apk` and `apks\evie\base.apk`. Tests also require Node.js.
- Find the bundle at `build\libs\patches-*.mpp`.
- Import the `.mpp` into Morphe Manager or
  [Morphe Desktop](https://github.com/MorpheApp/morphe-desktop).

Release versions must increase. Same-version retries verify the original tag
and release assets instead of replacing published bytes; Manager indexes are
updated only after the release is complete.

## License

This is an independent project. Original apps and trademarks belong to their
respective owners.

Licensed under [GPL-3.0](LICENSE). See [NOTICE](NOTICE) for additional notices.
Packaged third-party native libraries retain their upstream licenses.

Not affiliated with or endorsed by BBC, Evie, or Morphe.

AI assistance was used to generate these patches.
