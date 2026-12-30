# Mausam 2.0

Persona-driven Android weather client built for **Smart India Hackathon (SIH) — Problem Statement ID: 26076 (MoES / IMD)**, turning raw meteorological metrics into role-specific advisories with offline 7-day caching and English/Hindi audio briefings.

[![Build](https://img.shields.io/github/actions/workflow/status/sohamgoswami05/Mausam-Weather-App/android-ci.yml?branch=main&style=flat-square&label=Build)](https://github.com/sohamgoswami05/Mausam-Weather-App/actions/workflows/android-ci.yml)
![Latest APK Release](https://img.shields.io/badge/release-v3.8-0284c7?style=flat-square)
![GitHub Repo](https://img.shields.io/badge/repo-sohamgoswami05%2FMausam--Weather--App-181717?style=flat-square&logo=github)
![Platform](https://img.shields.io/badge/platform-Android%20%C2%B7%20Kotlin%202.0%20%C2%B7%20Compose-3ddc84?style=flat-square&logo=android)
![API](https://img.shields.io/badge/API-Open--Meteo%20%C2%B7%20Keyless-00b4d8?style=flat-square)
[![License: MIT](https://img.shields.io/badge/License-MIT-0F172A?style=flat-square)](LICENSE)

- **Latest Release:** [GitHub Releases (`/releases/latest`)](https://github.com/sohamgoswami05/Mausam-Weather-App/releases/latest)
- **Problem Statement:** `SIH 26076 — MoES / IMD`
- **Build Version:** `v3.8` (`versionCode 2`, `applicationId: com.imd.mausam2`)
- **Author:** Soham Goswami

| Hero Preview |
| :---: |
| `[PENDING]` Add emulator or device screenshots at `docs/assets/app_hero.png` once captured. |
<!-- ![Mausam 2.0 App Hero](docs/assets/app_hero.png) -->

---

## Problem Statement Coverage Matrix

| Official Objective | What the App Does | Code Module | UI Proof |
| :--- | :--- | :--- | :--- |
| Dynamic Weather UI | Renders WMO-code-driven atmospheric gradients and translucent cards for current temperature, feels-like, wind, humidity, UV, AQI, and 7-day/3-hourly forecasts. | `app/src/main/java/com/imd/mausam2/ui/components/AtmosphericBackground.kt`, `GlassCard.kt`, `HeroWeatherCard.kt`, `SevenDayForecastRow.kt` | `[PENDING]` |
| Critical Nowcast Ticker & Alerts | Displays a pulsing horizontal alert ticker, warning banner, and 4-stage IMD color guide (Green, Yellow, Orange, Red) with national helplines (112, 1070, 1077, 1554). | `app/src/main/java/com/imd/mausam2/domain/IMDAlertEngine.kt`, `ui/components/CriticalAlertsTicker.kt`, `ui/screens/AlertsScreen.kt` | `[PENDING]` |
| 7 Consumer Personas | First-run onboarding grid, chip filter bar, and card customizer backed by `PersonaType` (8 enum entries; `COMMUTE` and `PARENTS` share `CommuterCard.kt` for 7 distinct cards). | `app/src/main/java/com/imd/mausam2/data/model/WeatherModels.kt`, `ui/MausamDashboard.kt`, `ui/cards/*.kt`, `ui/components/OnboardingDialog.kt`, `ui/screens/PersonasScreen.kt` | `[PENDING]` |
| Radar & Lightning Visualization | Renders a 260 dp animated 360° Doppler sweep canvas with range rings, rainfall legend, and Damini proximity status card. | `app/src/main/java/com/imd/mausam2/ui/screens/RadarScreen.kt`, `ui/cards/SevereWeatherCard.kt` | `[PENDING]` |
| Bilingual English/Hindi + Audio Sahayak | 1-tap `EN` / `हि` toggle persisted in `SharedPreferences` plus Android `TextToSpeech` playback of persona-aware weather summaries. | `app/src/main/java/com/imd/mausam2/domain/SmartGlanceAI.kt`, `ui/MausamViewModel.kt`, `ui/components/HeroWeatherCard.kt` | `[PENDING]` |
| 7-Day Offline Caching | Persists serialized `CompleteWeatherData` JSON (including 7-day daily and 3-hourly slices) in `SharedPreferences("mausam2_cache")`, falling back to cached or synthetic city data offline. | `app/src/main/java/com/imd/mausam2/data/repository/WeatherRepository.kt` | `[PENDING]` |

---

## Persona & Feature Architecture

`PersonaType` in `WeatherModels.kt` defines 8 options mapped across 7 card composables (`COMMUTE` and `PARENTS` both render `CommuterCard.kt`). Default first-run active personas are Beach, Fitness, Health, Agriculture, and Commute.

| Persona | Card Composable | Key Metrics & Output | Data Source |
| :--- | :--- | :--- | :--- |
| Beachgoers & Coastal | `BeachCard.kt` | Wave/swell height, safety flag (`Safe` / `Caution` / `Dangerous`), 24-hour tide curve, water temp (`28°C`), high/low tide times | **Hybrid / Local:** Live Open-Meteo `wind_speed_10m` feeds wave formula for Mumbai, Goa (Panaji), Chennai; water temp, tide curve (`sin`), and tide times are hardcoded/simulated |
| Outdoor Fitness | `FitnessCard.kt` | Run score (`0–100`), best running window, thermal stress flag, cycling wind speed | **Rule engine on live data:** Live temp, AQI, rain probability, and wind speed fed into local penalty formula |
| Health & AQI | `HealthCard.kt` | `us_aqi`, `PM2.5`, `PM10`, UV index with SPF hint, asthma/N95 mask risk | **Live + fallback:** Open-Meteo Air Quality (`pm10`, `pm2_5`, `us_aqi`) & Forecast (`uv_index`); city AQI lookup table if AQ request fails |
| Agriculture & Kisan | `AgricultureCard.kt` | Soil moisture (`0–10 cm`), pesticide spray safety badge, Agromet/Meghdoot advisory | **Derived / static:** Moisture estimated from humidity + rain probability (clamped 22%–88%); spray rule checks `windSpeed < 18.0 && rainProb < 40`; Meghdoot text in `PersonasScreen.kt` is static |
| Commuters & Parents | `CommuterCard.kt` | School commute window (`07:00–09:00 AM`), road visibility (m), waterlogging risk | **Rule engine on live data:** Hourly `visibility`, daily `precipitation_probability_max`, and WMO `weather_code` |
| Travelers & Events | `TravelCard.kt` | Event comfort index (reuses `runScore`), bilingual packing advice, flight delay line; 5-city packing wizard in `PersonasScreen.kt` | **Rule engine + static:** Live temp/rain rules for packing text; flight status line and 5-city packing map (`London`, `Goa`, `Shimla`, `Mumbai`, `New Delhi`) are hardcoded |
| Storm Watchers | `SevereWeatherCard.kt` | Damini lightning proximity (km), hazard badge, disaster helplines (`1070` / `112`) | **Simulated from live WMO code:** Reports `8 km` when `weatherCode` is `95`, `96`, or `99`, otherwise `null` |

---

## Quick Start, APK Install & Build Commands

### Direct Android Install

Download the latest signed/prebuilt APK from [GitHub Releases](https://github.com/sohamgoswami05/Mausam-Weather-App/releases/latest) or scan the QR code below:

<img src="mausam_download_qr.png" width="160" alt="Download Mausam APK QR Code" />

### Build from Source

**Zero API keys are required.** All live network calls use Open-Meteo's keyless public HTTPS endpoints.

| Parameter | Value (verified from repo) |
| :--- | :--- |
| `minSdk` / `targetSdk` / `compileSdk` | `26` / `35` / `35` (`app/build.gradle`) |
| JDK | Java `17` (`JavaVersion.VERSION_17`, `jvmTarget = '17'`) |
| Gradle / AGP / Kotlin | `8.11.1` / `8.7.3` / `2.0.21` (`gradle-wrapper.properties`, `libs.versions.toml`) |
| Compose BOM | `2024.10.01` (`material3`, `material-icons-extended`) |

```bash
git clone https://github.com/sohamgoswami05/Mausam-Weather-App.git
cd Mausam-Weather-App
```

| Command (Linux/macOS) | Command (Windows PowerShell) | Purpose |
| :--- | :--- | :--- |
| `./gradlew assembleDebug` | `.\gradlew.bat assembleDebug` | Compile debug APK (`app/build/outputs/apk/debug/`) |
| `./gradlew assembleRelease` | `.\gradlew.bat assembleRelease` | Compile release APK (`minifyEnabled false`) |
| `./gradlew lint` | `.\gradlew.bat lint` | Run Android Lint static analysis |
| `./gradlew test` | `.\gradlew.bat test` | Run local JVM unit tests |

> **Local setup note:** `gradle.properties` does not hardcode `org.gradle.java.home`; ensure `JAVA_HOME` points to JDK 17 and Android SDK Platform 35 is configured in `local.properties` or `ANDROID_HOME`.

---

## Project Structure

```text
.github/workflows/android-ci.yml         # Android CI workflow (build & upload Mausam-v3.8.apk)
LICENSE                                  # MIT License
app/src/main/
├── AndroidManifest.xml                  # Permissions (INTERNET, ACCESS_NETWORK_STATE, FINE/COARSE_LOCATION)
├── res/
│   ├── drawable/ic_launcher_foreground.xml
│   ├── mipmap-anydpi-v26/               # Adaptive launcher icons
│   └── values/                          # app_name ("Mausam 2.0"), colors, themes
└── java/com/imd/mausam2/
    ├── MainActivity.kt                  # Edge-to-edge host, runtime location permission, FusedLocation + Geocoder
    ├── data/
    │   ├── api/WeatherApiService.kt     # Retrofit + OkHttp client for Open-Meteo Forecast & Air Quality
    │   ├── model/WeatherModels.kt       # PersonaType, IMDWarningLevel, CompleteWeatherData, Open-Meteo DTOs
    │   └── repository/WeatherRepository.kt  # Network orchestration, 7-city presets, SharedPreferences cache & fallback
    ├── domain/
    │   ├── IMDAlertEngine.kt            # WMO code Hindi/English mapper & 4-stage rule-based alert engine
    │   └── SmartGlanceAI.kt             # Bilingual persona-aware weather brief composer for TTS
    └── ui/
        ├── MausamDashboard.kt           # 4-tab Scaffold shell, Home LazyColumn feed, modal triggers
        ├── MausamViewModel.kt           # StateFlow state management, persona prefs, language toggle, Android TTS
        ├── theme/                       # Color.kt, Theme.kt (dark Material 3 palette)
        ├── cards/                       # AgricultureCard, BeachCard, CommuterCard, FitnessCard,
        │                                # HealthCard, SevereWeatherCard, TravelCard
        ├── components/                  # AtmosphericBackground, BottomNavBar, CardCustomizerDialog,
        │                                # CitySwitcherSheet, CriticalAlertsTicker, GlassCard,
        │                                # HeroWeatherCard, OnboardingDialog, PersonaQuickSelector, SevenDayForecastRow
        └── screens/                     # AlertsScreen, PersonasScreen, RadarScreen
```

---

## Data Sources, Prototype Disclosures & Production Roadmap

### Live Data (Keyless HTTPS)
- **Open-Meteo Forecast API** (`https://api.open-meteo.com/v1/forecast`): Current temperature, apparent temperature, humidity, precipitation, WMO `weather_code`, wind speed, UV index; hourly temperature, humidity, precipitation probability, weather code, visibility, wind speed; 7-day daily max/min temps, rain probability, max UV, max wind (`timezone=auto`).
- **Open-Meteo Air Quality API** (`https://air-quality-api.open-meteo.com/v1/air-quality`): Current `pm10`, `pm2_5`, and `us_aqi`.
- **Device Location:** Google Play Services `FusedLocationProviderClient` + Android `Geocoder` for GPS city resolution alongside 7 hardcoded Indian city presets (`New Delhi`, `Mumbai`, `Goa (Panaji)`, `Bengaluru`, `Ludhiana`, `Shimla`, `Chennai`).

### Simulated / Rule-Based Prototype Modules
- **Marine & Coastal Data:** `WeatherApiService.kt` does **not** call Open-Meteo's Marine API. `waveHeight` is estimated from wind speed for Mumbai, Goa (Panaji), and Chennai; water temp (`28°C`), tide timings (`04:15 PM`, `10:30 PM`), and the sinusoidal tide curve in `BeachCard.kt` are hardcoded/synthetic.
- **IMD 4-Stage Alerts:** `IMDAlertEngine.kt` applies local thresholds on temperature, rain probability, WMO code, AQI, and visibility (`windSpeed` is currently unused in rule checks). It does not ingest official IMD CAP XML/JSON feeds.
- **Doppler Radar & Damini Lightning:** `RadarScreen.kt` draws a simulated Compose `Canvas` sweep with static echo circles; `lightningProximityKm` is derived solely from WMO thunderstorm codes (`95`, `96`, `99` → `8 km`). No live radar tiles or IITM/Damini sockets are connected.
- **Agromet, Smart Glance & Packing Tools:** `SmartGlanceAI.kt` uses deterministic string templates (no LLM backend). Soil moisture, spray safety, and run score are local formulas. The Meghdoot Hindi crop bulletin and 5-city packing wizard in `PersonasScreen.kt` are static.
- **Offline Cache Policy:** `WeatherRepository.kt` persists the latest JSON payload per city and `cache_last_active` in `SharedPreferences` without timestamp TTL eviction or Room migration support.

### Production Roadmap
1. Integrate official **IMD Mausam / CAP alert feeds** and replace local threshold rules in `IMDAlertEngine.kt` with district-level polygon warnings.
2. Add **Open-Meteo Marine API** (or INCOIS coastal feeds) for measured wave height, swell period, sea surface temperature, and real tide stations.
3. Replace the simulated `RadarScreen.kt` canvas with georeferenced **IMD Doppler radar tiles** and a live **Damini / IITM-Pune** lightning strike stream.
4. Migrate `SharedPreferences` JSON caching to **Room** with explicit staleness timestamps, TTL expiry, and cache eviction.
5. Schedule background alert polling via **WorkManager** with Android notification channels for Orange/Red warnings.
6. Replace deprecated APIs identified during audit (`Geocoder.getFromLocation` on API 33+, Material 3 `Divider` / `LinearProgressIndicator(progress = Float)`), and add JVM/instrumented tests for `IMDAlertEngine`, `WeatherRepository`, and `SmartGlanceAI`.

---

## License

This project is licensed under the [MIT License](LICENSE).
