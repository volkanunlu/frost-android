<p align="center"><img src="images/icon.png" width="96" alt="Frost app icon" /></p>

<h1 align="center">Frost</h1>

<p align="center">A ski and snowboard companion app for Android.</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.vs.skiresort"><b>Get it on Google Play</b></a>
</p>

> This repository is a showcase. The app is live on Google Play and its source code is private.

<p align="center">
  <img src="images/onboarding.png" width="23%" alt="Onboarding screen" />
  <img src="images/discover.png" width="23%" alt="Resort list with snow depth and weather" />
  <img src="images/detail.png" width="23%" alt="Resort detail screen" />
  <img src="images/map.png" width="23%" alt="Resort area on the map" />
</p>

## Features

- **Resort discovery:** browse and search ski resorts, and filter them by country
- **Snow and weather:** current snow depth, temperature and conditions for each resort
- **Map:** open the area around a resort on an interactive map
- **Ski tracking:** record a session with GPS and see distance, average speed and top speed
- **Leaderboard:** compare top speeds with other skiers at the same resort
- **Comments:** share notes about a resort with other users
- **Ski bag:** keep a packing checklist
- **Turkish and English**, with light and dark themes

## Tech stack

| Area | Tools |
| --- | --- |
| Language and UI | Kotlin, Jetpack Compose, Material 3, Navigation Compose, Lottie, Coil |
| State | ViewModel, Coroutines, StateFlow |
| Data | Retrofit, Cloud Firestore, DataStore |
| Accounts | Firebase Authentication (email and Google sign-in) |
| Maps and location | Mapbox, Play Services Location |
| Weather and snow | OpenWeather, Open-Meteo |
| Translation | ML Kit on-device translation |
| Quality and delivery | Detekt, Android Lint, GitHub Actions, Firebase App Distribution, Crashlytics |

## How it is built

```mermaid
flowchart LR
    UI[Compose screens] --> VM[ViewModels]
    VM -- StateFlow --> UI
    VM --> FS[(Firestore)]
    VM --> OW[OpenWeather]
    VM --> OM[Open-Meteo]
```

Screens collect state from ViewModels through `StateFlow`. Resorts, comments and ski sessions live in Firestore, and leaderboard updates arrive through a snapshot listener.

Every push runs Lint and Detekt on GitHub Actions. Pushes to `main` also build a signed release and send it to testers through Firebase App Distribution.

## Team

Built by [Volkan Ünlü](https://github.com/volkanunlu) and Soner Kılınç.
