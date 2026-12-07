# Farm Guard

An Android farm monitoring and disease-reporting application built with **Kotlin**, **Jetpack Compose (Material 3)**, **Firebase**, and the **Open-Meteo Weather API**.

---

## Features

- **Telemetry Splash & Session Routing** (`SplashActivity` / `SplashScreen`)
  - Animated initialization screen displaying farm telemetry indicators (`TEMP`, `HUMIDITY`, `PUMP_STATUS`) and routing authenticated users directly to the dashboard or to login.
- **User Authentication** (`LoginActivity`, `RegisterActivity`)
  - Email and password sign-in and account registration backed by **Firebase Authentication**.
  - Google Sign-In client integration configured via `LoginActivity` and `strings.xml`.
- **Farm Overview Dashboard** (`MainActivity` / `DashboardScreen`)
  - **Live Weather Card**: Uses Google Play Services Location (`FusedLocationProviderClient`) and the **Open-Meteo** Forecast & Geocoding APIs to show current temperature, weather condition, and relative humidity (with a fallback to `"London"` if location is unavailable or denied).
  - **Sector Health Cards**: Overview cards for **Crop Health**, **Livestock Health**, **Aquaculture**, **Sensor Status**, and **Expert Support**.
  - **Profile & App Settings**: Interactive profile menu (display name & avatar picker, change-password dialog, logout) and settings menu with **Dark Mode** toggle (`ThemeState`) and language switcher (`English` / `Spanish`).
- **Disease Reporting & Diagnosis** (`ReportDiseaseActivity` / `ReportDiseaseScreen` / `DiagnosisResultScreen`)
  - Upload visual evidence from device storage, choose the affected farm sector (`North Field`, `South Field`, `East Orchard`, `West Greenhouse`, `Aquaculture Tank 1`), toggle environmental sensor context, and enter symptom descriptions.
  - Displays a diagnosis summary screen with disease name, confidence indicator, and recommended actions.
- **Report History** (`HistoryActivity` / `HistoryScreen`)
  - Lists past field reports and crop diagnostic statuses with timestamps and search/filter UI.

---

## Tech Stack

| Category | Technologies |
| --- | --- |
| **Language** | Kotlin `2.1.0` (JVM target `11`) |
| **UI** | Jetpack Compose (BOM `2025.01.01`), Material 3, Material Icons Extended, Coil Compose `2.7.0` |
| **Architecture & State** | Android Activities + Compose screens, `AndroidViewModel` (`WeatherViewModel`), `ThemeState` |
| **Networking** | Retrofit `2.11.0`, Gson Converter, OkHttp `4.12.0` (with HTTP logging interceptor), Open-Meteo API |
| **Backend & Services** | Firebase (`firebase-auth`, `firebase-firestore`, `firebase-storage`, `firebase-analytics`), Google Play Services Auth & Location (`21.3.0`) |
| **Build System** | Gradle (Kotlin DSL) with Version Catalog (`gradle/libs.versions.toml`), AGP `8.13.2` |

---

## Requirements & SDK Configuration

- **Android Studio**: Ladybug / Meerkat or newer recommended (supports AGP `8.13.2` & Kotlin `2.1.0`)
- **JDK**: Java `11` or higher
- **Android SDK**:
  - `compileSdk`: `35`
  - `minSdk`: `29` (Android 10)
  - `targetSdk`: `35`

---

## Project Structure

```text
app/src/main/java/com/example/farmguard/
├── SplashActivity.kt               # Entry launcher activity & auth session check
├── LoginActivity.kt                # Firebase email/password & Google Sign-In flow
├── RegisterActivity.kt             # Firebase user registration
├── MainActivity.kt                 # Main dashboard host activity
├── ReportDiseaseActivity.kt        # Disease report & diagnosis result host
├── HistoryActivity.kt              # Field report history host
├── adapters/
│   └── HistoryAdapter.kt           # RecyclerView adapter for Report items
├── data/network/
│   ├── WeatherApiService.kt        # Retrofit endpoints for Open-Meteo weather & geocoding
│   └── WeatherResponse.kt          # Data models for weather & geocoding JSON responses
├── models/
│   └── Report.kt                   # Firestore-compatible disease report data model
├── viewmodel/
│   └── WeatherViewModel.kt         # Location + Open-Meteo weather state management
└── ui/
    ├── SplashScreen.kt             # Animated telemetry splash UI
    ├── LoginScreen.kt              # Login Compose UI
    ├── RegisterScreen.kt           # Registration Compose UI
    ├── DashboardScreen.kt          # Dashboard, WeatherCard, Profile & Settings menus
    ├── ReportDiseaseScreen.kt      # Disease reporting form & image picker
    ├── DiagnosisResultScreen.kt    # Diagnosis summary & recommended actions UI
    ├── HistoryScreen.kt            # Report history list UI
    └── theme/                      # Material 3 colors, typography, Theme, and ThemeState
```

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Bhanupratap12singh/FarmGuard.git
   cd FarmGuard
   ```

2. **Configure Firebase**
   - Ensure `app/google-services.json` is configured for your Firebase project (with **Authentication** enabled for Email/Password and Google Sign-In).
   - Replace the placeholder in `app/src/main/res/values/strings.xml` if using Google Sign-In:
     ```xml
     <string name="default_web_client_id">YOUR_WEB_CLIENT_ID_HERE</string>
     ```

3. **Build & Run**
   - Open the project in Android Studio, let Gradle sync, and run the `app` configuration on an emulator or physical Android device (API 29+), or build from the command line:
     ```bash
     ./gradlew assembleDebug
     ```
     On Windows PowerShell:
     ```powershell
     .\gradlew.bat assembleDebug
     ```

---

## Permissions

Declared in `app/src/main/AndroidManifest.xml`:

- `INTERNET` — Weather API requests and Firebase connectivity
- `ACCESS_FINE_LOCATION` & `ACCESS_COARSE_LOCATION` — Local weather lookup on the dashboard
- `CAMERA`, `READ_MEDIA_IMAGES`, `READ_EXTERNAL_STORAGE` (max SDK 32) — Capturing or selecting visual evidence and profile pictures
