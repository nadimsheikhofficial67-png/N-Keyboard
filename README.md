# N Keyboard

A fast, compact, and highly customizable Android keyboard built with **Jetpack Compose** & **Material 3 Expressive**, featuring Gboard-style compact multi-row sizing, smart dynamic Bangla vowel-sign (কার / Matra) switching, Apple-style adaptive icons, rich themes & skins, and manual GitHub Releases updates.

---

## Key Features

### Smart Bangla Typing (Gboard-Style)
- **Dynamic Vowel / Kar (কার / Matra) Row:** When typing in **বাংলা (Bangla)** or **বাংলা (বাংলাদেশ)**, typing any consonant (e.g., `ম`, `ছ`, `স`) automatically transforms the top vowel row into combined consonant + matra keys (`মৃ মা মি মী মু মূ মে মৈ মো মৌ`), letting you insert `ৃ া ি ী ু ূ ে ৈ ো ৌ` with a single tap.
- **Independent Vowels Anytime:** Hold **Shift** or long-press any matra key to insert independent vowels (`অ আ ই ঈ উ ঊ এ ঐ ও ঔ`) whenever needed.
- **Bangla Phonetic (Avro) & Word Suggestions:** Includes Avro-style phonetic Bangla typing alongside built-in word prediction.

### Compact Multi-Row Sizing (All Languages)
- Multi-row layouts (5–6 rows, such as Bangla and other extended-alphabet languages) stay **compact like Gboard** instead of stretching across half the screen.
- Font sizes, key spacing, and row gaps automatically scale proportionally across portrait, landscape, floating, and one-handed modes.

### Themes, Skins & Visual Customization
- **Material You / Dynamic Colors** & custom seed colors.
- **Built-in & Custom Skins/Themes:** Liquid Glass, Material, Classic, Neon, Neumorph, Nothing, Samsung, Minecraft, plus custom theme import/export and custom background images/videos.
- **Apple-Style App Icons:** Switchable **Apple Dark** and **Apple Light** adaptive launcher icons (with Material You monochrome support).
- **Custom Fonts, Key Shapes, Animations & Haptics.**

### Productivity & Extras
- **100+ Languages** with per-language layouts and custom key remapping.
- **Clipboard History** with pinned clips and quick paste bar.
- **Emoji & GIF Search**, built-in **Translator**, **Glide (Swipe) Typing**, **Voice Input**, and **Plugin / Mod Support**.
- **Privacy-First & Manual GitHub Updates:** Auto-update checking is **OFF by default**. Whenever a new release is published on GitHub Releases, you can manually check and install updates directly from **Settings → About → Check for updates**.

---

## Installation

1. Go to the **[Releases](https://github.com/nadimsheikhofficial67-png/N-Keyboard/releases)** page.
2. Download the latest `NKeyboard-x.x.x-release.apk`.
3. Install the APK on your Android device (Android 8.0 / API 26 or higher).
4. Open **N Keyboard**, enable it in Android Input Method settings, and select it as your default keyboard.

---

## Building from Source

- **Requirements:** JDK 17, Android SDK (API 35), Android NDK `28.2.13676358`.
- Run:
  ```bash
  ./gradlew assembleRelease
  ```
- Output APK: `app/build/outputs/apk/release/app-release.apk`

---

## Author

- **Nadim Mahmud** — [github.com/nadimsheikhofficial67-png](https://github.com/nadimsheikhofficial67-png)
- Repository: [github.com/nadimsheikhofficial67-png/N-Keyboard](https://github.com/nadimsheikhofficial67-png/N-Keyboard)
