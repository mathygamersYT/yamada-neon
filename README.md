<div align="center">

<img src="docs/hero.png" alt="Yamada Neon: the ColorOS Control Centre in three color themes" width="100%">

# Yamada Neon

**The ColorOS Control Centre in your own colors.**

Unofficial fork of [Yamada by immorgue](https://github.com/immorgue/immo.yamada) · LSPosed module

[**Download Yamada Neon**](https://github.com/mathygamersYT/yamada-neon/releases/latest) · [Original Yamada](https://github.com/immorgue/immo.yamada/releases/latest) · [Русский (original)](README.ru.md)

</div>

## Themes

<img src="docs/themes.png" alt="Six color combinations with their swatches" width="100%">

The screens come from a real device; the phone frames are mockups. The carrier name, card digits, active app and song were removed. These combinations are examples you can build in **Button appearance → Colors**, not built-in presets. Bars follow the active tiles, and icons use automatic contrast.

| | Active tiles | Inactive tiles | Backdrop |
|---|---|---|---|
| **Graphite** | `#A3A8B0` | Original | Original |
| **Steel** | `#8EA3B8` | `#4A5B70` | `#4F6277` |
| **Sage** | `#A3B59A` | `#566650` | `#5F7A5A` |
| **Sand** | `#D8C3A5` | `#75654F` | `#8A7355` |
| **Rosewood** | `#C9A3A0` | `#745250` | `#7D5654` |

<img src="docs/themes.gif" alt="The Control Centre changing between themes" width="300" align="right">

## Original or Neon?

| | Yamada 1.0.180 | Yamada Neon |
|---|:---:|:---:|
| Movable and resizable tiles, folders, panel rail | ✅ | ✅ |
| Lock-screen widgets | ✅ | ✅ |
| Corner rounding, icon size, dark or light theme | ✅ | ✅ |
| Brightness of the white on tiles and bars | — | ✅ |
| Colors for tiles, bars, active icons, inactive tiles and backdrop | — | ✅ |
| Automatic black or white icons | — | ✅ |
| Preview in the app and quick brightness styles | — | ✅ |
| Inactive tile opacity and background darkness | — | ✅ |
| Hide tile names | — | ✅ |
| Spanish | — | ✅ |
| Maintained by | immorgue | this fork |

Everything in the first three rows is the work of the original project. If you don't need the color options, use the original.

Brightness and volume icons keep their own colors, and background colors need the Dark or Light Control Centre theme.

<br clear="right">

## Credits

Yamada Neon exists thanks to the people who made Yamada:

- **[immorgue](https://github.com/immorgue)**: author of Yamada.
- **Seraphim**: Panel Rail, the side rail with extra panels.
- **Kostubet** ([Kostubet Topics](https://t.me/KostubetTopics)): UI source code and reference.
- **[ntipac](https://github.com/ntipac)**: performance work in the shade.
- **[suqi8](https://github.com/suqi8)**: the COUI interface library.

The original has no published license, so its authors keep all rights to their code. This fork is not affiliated with or endorsed by them, and will take down anything they ask to have removed. To support the project, use the donation link in the app, which still goes to its author.

## Before you install

Yamada Neon keeps the package name `immo.yamada` but is signed with a different key. It replaces the original instead of installing beside it, and Android normally asks you to uninstall the original first, which erases its settings. Restart System UI after every update, or the module stays inactive.

Tested on one device: OnePlus 15R (CPH2767) with Android 17.

## Setup

1. Install Yamada on a rooted ColorOS device with LSPosed that supports libxposed API 102.
2. In LSPosed, enable Yamada for **System UI** (`com.android.systemui`) and **Wallpapers & style** (`com.oplus.wallpapers`).
3. Restart the affected processes or reboot. Open Yamada and enable **Resizable tiles** or configure your lock-screen widgets.

Compatibility depends on the firmware build.

## Build

Use JDK 17 and Android SDK Platform 37.

```sh
./gradlew :app:assembleDebug
```

On Windows, use `gradlew.bat`. The APK is written to `app/build/outputs/apk/debug/`.

## Translations

Copy [the English strings](app/src/main/res/values/strings.xml) to `app/src/main/res/values-<language>/strings.xml`. Keep resource names, format placeholders such as `%1$d`, and the Android XML escaping. Omit entries marked `translatable="false"` and include the plural forms required by your language. Add the BCP 47 tag to [locales_config.xml](app/src/main/res/xml/locales_config.xml) and open a PR. For regional variants, use Android’s BCP 47 directory format, for example `values-b+pt+BR`. The app picker reads the same locale list as Android’s app-language settings.

## Bugs

Include your device model, firmware build, Yamada version, and steps to reproduce. Attach the bug report from Yamada settings if available. For the additions of this fork, use [its own issues](https://github.com/mathygamersYT/yamada-neon/issues). Check that a problem also happens in the original before reporting it [upstream](https://github.com/immorgue/immo.yamada/issues).
