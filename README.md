# SESS Mobile — Shiraz University Portal App

Native Android client for Shiraz University's SESS portal (`sess.shirazu.ac.ir`), built with **Kotlin** and **Jetpack Compose** featuring a Material 3 Shiraz University theme, automated login script injection, and a native-to-WebView bridge.

<p align="center">
  <img src="assets/ui_preview.png" alt="SESS Mobile Android UI Preview" width="90%" />
</p>

## ✨ Features

- **Material 3 Shiraz University Theme**: Light and dark color palettes tuned for readability.
- **Home Dashboard & Quick Links**: Fast access to courses, schedules, exam cards, tuition, and customizable shortcuts (`EditShortcutDialog`, `QuickLinksSheet`).
- **Automated WebView Bridge**: `SessScriptInjector` and `SessWebBridge` handle seamless portal navigation and credential injection.
- **Captcha & Session Awareness**: Built-in `CaptchaAlertBanner`, `SessionInfoDialog`, and `DebugConsoleSheet` for diagnostics.
- **Local Preferences**: Securely stores user settings and credentials via `PreferencesManager`.

## 🛠️ Tech Stack

- **Kotlin** & **Jetpack Compose** (Material 3)
- **Android WebView** with custom JS bridge & script injection
- **MVVM** (`SessViewModel`, `SessMainScreen`)
