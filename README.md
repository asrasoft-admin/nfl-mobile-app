# NFL Mobile App (ActiveMedia Field Activation App)

[![React Native](https://img.shields.io/badge/React%20Native-0.65.1-61DAFB.svg?logo=react)](https://reactnative.dev/)
[![React](https://img.shields.io/badge/React-17.0.2-61DAFB.svg?logo=react)](https://reactjs.org/)
[![Redux](https://img.shields.io/badge/State-Redux-764ABC.svg?logo=redux)](https://redux.js.org/)
[![AWS S3](https://img.shields.io/badge/Storage-AWS%20S3%20%2B%20Cloudinary-FF9900.svg)](https://aws.amazon.com/)

A **React Native (`0.65.1`)** mobile application (`asra-soft-dds-mobile-app` / `activemedia`) built for **National Foods Limited (NFL)** and **ActiveMedia** field representatives to execute Door-to-Door Sales (DDS) consumer activations, retail shopkeeper audits, facial-recognition supervisor login, GPS location tracking, and offline-capable media capture.

---

## Table of Contents

- [Project Context](#project-context)
- [Core Capabilities](#core-capabilities)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Engineering Notes](#engineering-notes)

---

## Project Context

**NFL Mobile App** equips field canvassers and supervisors with mobile workflows synced to the NFL DDS backend portal. Compared to earlier baselines, this codebase extends field activation screens with **Face Recognition login (`FaceLogin`, `FaceRecognitionScreen`)**, offline customer detail sync (`SaveCustomerDetails` / `SyncDetails`), background location tasks, audio recording, and compressed photo capture.

---

## Core Capabilities

- **Field Activation & Retail Audit Screens (`src/pages/`, `src/app/index.js`)**:
  - `Welcome`, `Login`, `OTPVerification`, `FaceLogin` (`NumberScreen`), `FaceRecognitionScreen`.
  - `SupervisorDetail`, `CustomerDetail`, `ShopkeeperDetail` (`ShopkeerDetail`), `Deals`, `ProductCheckList`, `UserSummary`, and `SyncDetails`.
- **Media, Audio & Compression (`react-native-image-picker`, `react-native-compressor`, `react-native-audio-recorder-player`)**: Captures compressed field photos and recorded audio clips uploaded via `aws-sdk` / `cloudinary-react-native` / `react-native-fs`.
- **Background GPS & Sync (`src/services/BackgroundTask.js`, `react-native-geolocation-service`, `react-native-background-task`)**: Tracks field agent coordinates in the background and handles offline sync queues.
- **Stage / Prod Environment Switching (`src/config/`)**: Separate `stage.js` and `prod.js` configuration modules.

---

## Architecture

```mermaid
flowchart LR
    Agent["Field Representative\n(Android / iOS)"] --> RN["React Native 0.65.1 App\n(src/app/index.js + Native Stack)"]
    RN <--> Redux["Redux Store\n(src/Redux/) + AsyncStorage"]
    RN --> Bg["BackgroundTask.js\n(Geolocation + Background Timer)"]
    RN -->|REST + OTP| Backend["NFL DDS Backend API\n(axios)"]
    RN -->|Media Upload| Media["AWS S3 & Cloudinary"]
```

---

## Project Structure

```text
nfl-mobile-app/
├── __tests__/              # Jest App-test.js
├── android/                # Native Android project
├── ios/                    # Native iOS Xcode project (activemedia)
├── src/
│   ├── app/index.js        # Root navigation stack (15 screens)
│   ├── assets/             # App imagery & icons
│   ├── common/             # Shared UI components (Footer, ErrorModal, SignOut)
│   ├── config/             # Environment configs (index.js, stage.js, prod.js)
│   ├── dummyData/          # Offline/mock fixtures
│   ├── helpers/            # API fetch helpers (fetchDeals, etc.)
│   ├── pages/              # Screen components (Login, Deals, FaceRecognition, SyncDetails, etc.)
│   ├── Redux/              # store.js, rootReducers.js, actions & types
│   ├── schemas/            # Validation schemas
│   ├── services/           # BackgroundTask.js
│   └── utils/              # Responsive layout utilities
├── App.js
├── index.js
└── package.json
```

---

## Tech Stack

- **Core**: `react` (`17.0.2`), `react-native` (`0.65.1`), `@react-navigation/native` (`^6.0.4`), `@react-navigation/native-stack`
- **State & Forms**: `redux`, `react-redux`, `react-hook-form`, `@hookform/resolvers`, `@react-native-community/async-storage`
- **Device & Cloud**: `aws-sdk`, `cloudinary-react-native`, `react-native-geolocation-service`, `react-native-image-picker`, `react-native-compressor`, `react-native-audio-recorder-player`, `react-native-background-task`, `axios`

---

## Getting Started

```bash
git clone <repository-url>
cd nfl-mobile-app
yarn install

# Start Metro
yarn start

# Run on Android
yarn android

# Run on iOS (macOS: cd ios && pod install && cd ..)
yarn ios
```

---

## Engineering Notes

- Uses React Native `0.65.1` (`factoryReset.sh` is included for cleaning Metro/native caches).
- Keep AWS/Cloudinary credentials out of committed config files in `src/config/`.
