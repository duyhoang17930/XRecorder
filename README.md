<p align="center">
  <img src=".github/assets/banner.svg" alt="3HRecorder: Android screen recorder and non-destructive media editor" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Android-API_24%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android API 24+">
  <img src="https://img.shields.io/badge/Version-0.1.0-FF7A45?style=flat-square" alt="Version 0.1.0">
  <img src="https://img.shields.io/badge/Languages-12-6B7280?style=flat-square" alt="Languages 12">
</p>

<p align="center">
  <a href="#preview">Preview</a> ·
  <a href="#features">Features</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#status">Status</a> ·
  <a href="docs/README.md">Docs</a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=flutter,dart,kotlin,androidstudio" alt="Built with flutter, dart, kotlin, androidstudio">
</p>

**3HRecorder** records the screen, takes and annotates screenshots, and edits the result without touching
the original files. It is built with Flutter on top of native Android MediaProjection and Media3.

<a id="preview"></a>

## 📱 From recording to editing

Explore the library, recording controls and editors. Additional settings and photo views use Flutter test data and sample artwork.

<table>
  <tr>
    <td align="center" width="20%"><a href=".github/assets/library.png"><img src=".github/assets/library.png" alt="Video library" width="170"></a></td>
    <td align="center" width="20%"><a href=".github/assets/create.png"><img src=".github/assets/create.png" alt="Create menu" width="170"></a></td>
    <td align="center" width="20%"><a href=".github/assets/setup.png"><img src=".github/assets/setup.png" alt="Recording setup" width="170"></a></td>
    <td align="center" width="20%"><a href=".github/assets/edit.png"><img src=".github/assets/edit.png" alt="Studio" width="170"></a></td>
    <td align="center" width="20%"><a href=".github/assets/editor.png"><img src=".github/assets/editor.png" alt="Timeline" width="170"></a></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Video library</b></sub></td>
    <td align="center"><sub><b>Create menu</b></sub></td>
    <td align="center"><sub><b>Recording setup</b></sub></td>
    <td align="center"><sub><b>Studio</b></sub></td>
    <td align="center"><sub><b>Timeline</b></sub></td>
  </tr>
</table>

<details>
<summary>More recording controls, photo tools and light mode</summary>

<table>
  <tr>
    <td align="center" width="20%"><a href=".github/assets/advanced.png"><img src=".github/assets/advanced.png" alt="Advanced controls" width="170"></a></td>
    <td align="center" width="20%"><a href=".github/assets/audio.png"><img src=".github/assets/audio.png" alt="Audio and video" width="170"></a></td>
    <td align="center" width="20%"><a href=".github/assets/photo.png"><img src=".github/assets/photo.png" alt="Photo editor" width="170"></a></td>
    <td align="center" width="20%"><a href=".github/assets/toolbox.png"><img src=".github/assets/toolbox.png" alt="Drawing tools" width="170"></a></td>
    <td align="center" width="20%"><a href=".github/assets/library-light.png"><img src=".github/assets/library-light.png" alt="Light theme" width="170"></a></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Advanced controls</b></sub></td>
    <td align="center"><sub><b>Audio and video</b></sub></td>
    <td align="center"><sub><b>Photo editor</b></sub></td>
    <td align="center"><sub><b>Drawing tools</b></sub></td>
    <td align="center"><sub><b>Light theme</b></sub></td>
  </tr>
</table>

</details>

### From capture to finished video

| 01 · Capture | 02 · Create | 03 · Share |
| --- | --- | --- |
| Record the screen or take a screenshot | Edit a draft, add annotations or subtitles | Queue an MP4 or GIF export and share from the library |

<a id="features"></a>

## ✨ Features

| | |
| --- | --- |
| 🎥 **Record** | Screen with audio and facecam, pause and resume, timers, recovery after an interruption |
| 📸 **Capture** | Screenshots with crop and annotation |
| ✂️ **Edit** | Trim, split, merge, crop, rotate and effects, saved as drafts |
| 💬 **Subtitles** | Offline speech to text with whisper.cpp, timed editing, SRT export or burn-in |
| 📤 **Export** | MP4 and GIF through an export queue |
| 🗂️ **Library** | Preview, share, rename, trash and restore, with folder access through SAF |
| 🎨 **Interface** | Dark, Light or System theme, in 12 languages |

> [!NOTE]
> Internal audio needs Android 10 (API 29) or later. Codecs and camera behavior depend on the device.
> Keep the app open while exporting.

<a id="getting-started"></a>

## 🚀 Getting started

```sh
flutter pub get
flutter run -d <android-device-id>
```

## ✅ Tests and release build

```sh
flutter analyze
flutter test
flutter test integration_test/editor_engine_test.dart -d <android-device-id>
flutter build apk --release
```

Integration recording tests require accepting Android permission and screen-sharing prompts. Test media is saved to the device. Release builds are unsigned unless all four environment variables are configured: `XRECORDER_STORE_FILE`, `XRECORDER_STORE_PASSWORD`, `XRECORDER_KEY_ALIAS`, `XRECORDER_KEY_PASSWORD`. Never commit signing material. A release artifact is not permission to publish; identity, signing, privacy/store declarations and device validation must be completed first.

### 📚 Project references

- [Current documentation, ownership contracts and historical reports](docs/README.md)
- [TASK07 P2/P3 globalization, native regression and remaining gates](docs/implementation/TASK_07_FINAL_REPORT_VI.md)
- [Product specification](docs/APP_SPEC_VI.md)
- [Technology research](docs/TECH_STACK_RESEARCH_VI.md)
- [Reference index](docs/REFERENCE_INDEX.md)
- [UI/UX, design system and representative screenshots](docs/ui/README.md)
- [Performance measurements and limitations](docs/performance/README.md)
- [Physical-device usability scenarios](docs/ui/USABILITY_TEST_VI.md)

### 🔧 Developer notes

<details>
<summary>UI behavior, safe visual checks and emulator setup</summary>

The current UI keeps offline Manrope, uses Lucide through `AppIcons`, and shows capture states with both an icon and a label. See [representative screenshots](docs/ui/README.md#ảnh-đại-diện).

Screenshot asks for fresh system consent, minimizes the app after approval, then captures one PNG after three seconds. Return to the app for a compact `Screenshot saved` notification with View/close; it hides after five foreground seconds. Screenshot has no recording timer, Pause or Stop controls. Light surfaces and the idle primary action use the existing brand colors; recording-active states remain red.

Run visual/profile checks only on a test emulator with data you can replace. On this Flutter SDK, `flutter drive` uninstalls its app when it finishes unless `--keep-app-running` is supplied; this resets private app data. Use the following command and reinstall the production entry point afterward without uninstalling:

```sh
flutter drive --no-dds --profile --keep-app-running --driver=test_driver/design_system_driver.dart --target=integration_test/design_system_test.dart -d <test-device-id>
flutter build apk --debug
```

Task 02.1 has a guarded runner which verifies the dedicated AVD name before touching the test app:

```powershell
.\tool\verify_ui.ps1 -Mode visual
# Native mode also needs accepting capture prompts and choosing Movies/XRecorder.
.\tool\verify_ui.ps1 -Mode native
```

It requires `ThreeHRecorder_Task021` on `emulator-5560`, uses debug assertions and `--keep-app-running`, and saves generated evidence under `build/verification/`. The `docs/ui/` and `docs/performance/` folders keep curated summaries only. Media updates use Android content events plus a change check on resume; there is no periodic library polling. Build `lib/main.dart` afterward and reinstall that APK with `adb -s <verified-test-device> install -r`, without uninstalling.

</details>

<a id="status"></a>

## 🚧 Status

Livestreaming is deferred under [issue #1](https://github.com/duyhoang17930/XRecorder/issues/1). Ads, premium
entitlements, floating recording controls and shake-to-stop are not available. Physical-device and production
release checks are still open; see [release validation](docs/xrecorder/phase_13_validation.md).
