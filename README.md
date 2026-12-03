# AR POC (`vrproject`) — Cross-Platform React Native Augmented Reality

[![React Native](https://img.shields.io/badge/React%20Native-0.74.1-61DAFB.svg?logo=react)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-51.0.9-000020.svg?logo=expo)](https://expo.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.3.3-3178C6.svg?logo=typescript)](https://www.typescriptlang.org/)
[![Android ARCore](https://img.shields.io/badge/Android-ARCore%20%2B%20Sceneform-3DDC84.svg)](https://developers.google.com/ar)
[![iOS RealityKit](https://img.shields.io/badge/iOS-ARKit%20%2F%20RealityKit-000000.svg)](https://developer.apple.com/augmented-reality/)

A cross-platform **React Native (`0.74.1`)** Augmented Reality Proof-of-Concept (`vrproject`) bridging native **Android ARCore / Sceneform (`ar_soft_scene_form`)** and **iOS ARKit / RealityKit (`ARModule`, `.rcproject`, `.usdz`)** to render interactive 3D AR experiences from TypeScript.

---

## Table of Contents

- [Project Context](#project-context)
- [Core Capabilities](#core-capabilities)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running on Android & iOS](#running-on-android--ios)
- [Engineering Notes](#engineering-notes)

---

## Project Context

**AR POC** evaluates native 3D Augmented Reality rendering inside a React Native TypeScript application across both mobile platforms without relying on third-party cross-platform AR SaaS SDKs. On **Android**, it embeds a custom Kotlin/Java Sceneform & Filament library module (`android/ar_soft_scene_form`) exposed to JS via `ARViewManager`. On **iOS**, it bridges a native Objective-C/Swift `ARModule` launching Reality Composer scenes (`Glasses.rcproject`, `PartyGlasses.rcproject`) and USDZ 3D models (`bench.usdz`, `tgt.usdz`).

---

## Core Capabilities

- **Cross-Platform Native AR Bridge (`App.tsx`)**
  - **Android (`ARViewManager`)**: Requests runtime `CAMERA` permission via `PermissionsAndroid`, mounts `requireNativeComponent('ARViewManager')`, and dispatches `UIManager.dispatchViewManagerCommand` (`Commands.create`) to initialize the native AR view.
  - **iOS (`NativeModules.ARModule`)**: Invokes `ARModule.startARSession()` (`ios/ARModule.h`) to launch the native iOS AR experience.
- **Android Sceneform & Filament Module (`android/ar_soft_scene_form/`)**
  - Custom Android library module (`com.google.ar.sceneform`, `compileSdk 34`, `minSdk 24`, Java/Kotlin 17) bundling **ARCore (`1.31.0`)**, **Filament (`1.21.1`)**, and uncompressed `filamat`/`ktx` rendering assets.
- **iOS Reality Composer & USDZ Assets (`ios/`)**
  - Includes `Glasses.rcproject`, `PartyGlasses.rcproject`, `bench.usdz`, `tgt.usdz`, and Swift bridging header (`vrproject-Bridging-Header.h`).

---

## Architecture

```mermaid
flowchart TD
    JS["React Native TypeScript UI\n(App.tsx)"] -->|Platform.OS === 'android'| AndroidBridge["requireNativeComponent('ARViewManager')\n+ UIManager.dispatchViewManagerCommand"]
    JS -->|Platform.OS === 'ios'| IOSBridge["NativeModules.ARModule\nstartARSession()"]
    AndroidBridge --> Sceneform["android/ar_soft_scene_form\n(ARCore 1.31 + Filament 1.21)"]
    IOSBridge --> RealityKit["ios/vrproject + ARModule\n(ARKit / RealityKit + .rcproject / .usdz)"]
```

---

## Project Structure

```text
ar-poc/
├── __tests__/
│   └── App.test.tsx                # Jest component test
├── android/
│   ├── app/                        # Main Android React Native host app
│   ├── ar_soft_scene_form/         # Custom Sceneform + ARCore + Filament Android library module
│   ├── build.gradle
│   └── settings.gradle
├── ios/
│   ├── Glasses.rcproject/          # Reality Composer face/glasses AR project
│   ├── PartyGlasses.rcproject/     # Reality Composer party glasses AR project
│   ├── Preview Content/            # 3D USDZ assets (bench.usdz, tgt.usdz)
│   ├── vrproject/                  # iOS app target (AppDelegate, Info.plist, PrivacyInfo.xcprivacy)
│   ├── ARModule.h                  # Native iOS AR module interface
│   ├── vrproject-Bridging-Header.h # Swift/Obj-C bridging header
│   └── Podfile
├── App.tsx                         # Cross-platform AR permission & native view/module entry
├── index.js                        # React Native root registry
├── app.json                        # App manifest (`vrproject`)
├── package.json                    # Dependencies, scripts & Yarn 3.6.4 config
└── tsconfig.json
```

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **JS / Framework** | `react` (`18.2.0`), `react-native` (`0.74.1`), `expo` (`^51.0.9`), `typescript` (`~5.3.3`) |
| **Android AR** | Kotlin/Java 17, `com.google.ar.sceneform` (`ar_soft_scene_form`), ARCore `1.31.0`, Filament `1.21.1` (`minSdk 24`, `compileSdk 34`) |
| **iOS AR** | ARKit / RealityKit, Reality Composer (`.rcproject`), USDZ 3D assets, Objective-C/Swift bridge |
| **Tooling** | Yarn `3.6.4`, Jest (`^29.6.3`), ESLint, Prettier, Ruby `Gemfile` (CocoaPods) |

---

## Getting Started

### Prerequisites

- **Node.js `>=18`** & **Yarn `3.6.4`** (via Corepack or `.yarn/releases/yarn-3.6.4.cjs`)
- **Android**: Android Studio, JDK 17, Android SDK 34, and a physical **ARCore-supported Android device** (recommended for AR testing)
- **iOS (macOS only)**: Xcode, Ruby/Bundler (`Gemfile`), CocoaPods, and a physical **ARKit-supported iOS device**

### Installation

```bash
git clone <repository-url>
cd ar-poc
yarn install
```

For iOS:

```bash
cd ios && bundle exec pod install && cd ..
```

### Running on Android & iOS

```bash
# Start Metro bundler
yarn start

# Build & run on Android
yarn android

# Build & run on iOS
yarn ios

# Clean Android Gradle build
yarn clean
```

---

## Engineering Notes

- **Physical Devices Required**: Camera-based ARCore (`android`) and ARKit/RealityKit (`ios`) features require physical AR-capable hardware rather than standard emulators/simulators.
- **Conditional Hook Call in `App.tsx`**: `Section` currently places `useEffect` inside `if (Platform.OS === 'ios')`; if refactoring `App.tsx`, hoist platform checks inside `useEffect` to keep React hook call order unconditional across renders.
