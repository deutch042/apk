# Zad Muslim Mobile App

An Islamic mobile application built with React Native (Expo) featuring:

- **Quran Reader** - Text-based Quran with audio recitation from 4 reciters
- **Prayer Times** - Offline calculation using the adhan library
- **Background Adhan** - Notifications even when app is closed
- **Azkar** - Daily remembrances with Tasbeeh counter
- **Hadith Collection** - Sahih Bukhari selections
- **Qibla Compass** - Direction to Makkah
- **Hijri Calendar** - Islamic calendar
- **Names of Allah** - 99 Beautiful Names
- **Quran Radio** - Live streaming stations
- **Daily Goals** - Track spiritual progress
- **Salawat Counter** - Blessings on the Prophet ﷺ

## Features

- ✅ **Offline Prayer Times** - Calculate without internet
- ✅ **Background Adhan** - Works when app is closed
- ✅ **Audio Caching** - Quran audio streams and caches
- ✅ **4 Quran Reciters** - Yasser, Mishary, Maher, Minshawi
- ✅ **Arabic/English** - Full RTL support
- ✅ **Dark Theme** - Easy on the eyes

## Setup

```bash
# Install dependencies
npm install

# Generate Android project
npx expo prebuild --platform android

# Build debug APK
npx expo run:android

# Or build release APK
eas build -p android --profile preview
```

## Project Structure

```
src/
├── services/       # PrayerService, AudioService, NotificationService
├── stores/        # Zustand stores (settings, quran, azkar, app)
├── hooks/         # usePrayerTimes, useLocation, useAudioPlayer
├── screens/      # 13 screens (Home, Quran, Prayer, Azkar, etc.)
├── navigation/    # Bottom tab navigation
├── data/          # Static JSON data
├── assets/        # Audio files, fonts, images
├── types/         # TypeScript interfaces
└── utils/         # Constants, helpers
```

## API Sources

- **Quran Text**: api.alquran.cloud
- **Quran Audio**: everyayah.com (4 reciters)
- **Prayer Calculation**: adhan library (local)

## Tech Stack

- Expo SDK 50
- React Native 0.73
- TypeScript
- Zustand (state management)
- React Navigation (bottom tabs)
- Expo modules (av, location, notifications, file-system)

## Requirements

- Node.js 18+
- Android Studio (for Android builds)
- Expo account (for EAS Build)
