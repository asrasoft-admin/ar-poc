# AR POC (`vrproject`)

[![React Native](https://img.shields.io/badge/React%20Native-0.74.1-61DAFB.svg?logo=react)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-51.0.9-000020.svg?logo=expo)](https://expo.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.3.3-3178C6.svg?logo=typescript)](https://www.typescriptlang.org/)
[![Android ARCore](https://img.shields.io/badge/Android-ARCore%20%2B%20Sceneform-3DDC84.svg)](https://developers.google.com/ar)
[![iOS RealityKit](https://img.shields.io/badge/iOS-ARKit%20%2F%20RealityKit-000000.svg)](https://developer.apple.com/augmented-reality/)

A cross-platform **Augmented Reality (AR) Proof of Concept** built with **React Native (`0.74.1`)** and **TypeScript**, bridging native AR rendering pipelines on **Android (ARCore + Sceneform / Filament)** and **iOS (ARKit + RealityKit + SwiftUI)**.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [1. Clone & Install Dependencies](#1-clone--install-dependencies)
  - [2. Run on Android](#2-run-on-android)
  - [3. Run on iOS](#3-run-on-ios)
- [Available Scripts](#available-scripts)
- [Project Structure](#project-structure)
- [Native Bridge Reference](#native-bridge-reference)
  - [Android (`ARViewManager`)](#android-arviewmanager)
  - [iOS (`ARModule`)](#ios-armodule)
- [Permissions & Device Capabilities](#permissions--device-capabilities)
- [3D & Media Assets](#3d--media-assets)
- [Testing & Code Quality](#testing--code-quality)
- [Known Limitations & POC Notes](#known-limitations--poc-notes)
- [Troubleshooting](#troubleshooting)

---

## Overview

`ar-poc` (registered under the React Native app name `vrproject`) demonstrates how to expose hardware-accelerated native AR experiences inside a React Native application without relying on third-party cross-platform AR wrappers:

- **Android** embeds an ARCore `ArFrontFacingFragment` inside a custom React Native `SimpleViewManager` (`ARViewManager`) backed by a vendored Sceneform library (`:ar_soft_scene_form`) and Filament glTF rendering.
- **iOS** exposes a Swift/Objective-C `RCTBridgeModule` (`ARModule`) that presents a full-screen SwiftUI `ARViewContainer` powered by ARKit and RealityKit, supporting face tracking, 360° looping video virtual backgrounds, world/body tracking toggles, and frame capture.

---

## Features

| Capability | Android (ARCore + Sceneform) | iOS (ARKit + RealityKit) |
| :--- | :--- | :--- |
| **Front-Camera Face Tracking** | `ArFrontFacingFragment` + `AugmentedFaceNode` | `ARFaceTrackingConfiguration` |
| **3D Face Overlays** | glTF model (`models/fox.glb`) + texture (`textures/freckles.png`) | Reality Composer scene (`Glasses.rcproject` via `Glasses.loadFace()`) |
| **Virtual Background** | Textured 3D backdrop plane (`backgrounds/scene_1.jpg`) | 360° inverted sphere with looping `AVPlayer` `VideoMaterial` (`SampleVideo2.mp4`) |
| **Camera Switching** | Front-facing AR fragment | Front (`ARFaceTrackingConfiguration`) ↔ Rear (`ARWorldTrackingConfiguration` with horizontal/vertical planes & `.personSegmentationWithDepth`) |
| **3D World / Target Models** | Bundled `.glb` assets (`dragon.glb`, `cube.glb`, `Rabbit.glb`, etc.) | USDZ target (`Preview Content/tgt.usdz`) with `ARBodyTrackingConfiguration` + `.personSegmentation` toggle |
| **Photo Capture** | — | In-app AR viewport snapshot (`UIGraphicsImageRenderer`) with modal preview |

---

## Architecture

```mermaid
flowchart TB
    JS["React Native Entry (App.tsx)<br/>Runtime Camera Permission & Platform Routing"]

    JS -->|"Platform.OS === 'android'<br/>requireNativeComponent('ARViewManager')<br/>UIManager.dispatchViewManagerCommand('create')"| AND_PKG["ARPackage.kt<br/>Registers ARViewManager"]
    JS -->|"Platform.OS === 'ios'<br/>NativeModules.ARModule.startARSession()"| IOS_BRIDGE["ARModuleBridge.m<br/>RCT_EXTERN_MODULE(ARModule)"]

    subgraph Android Native Layer
        AND_PKG --> AND_MGR["ARViewManager.kt<br/>SimpleViewManager&lt;FrameLayout&gt;"]
        AND_MGR --> AND_FRAG["ArFrontFacingFragment<br/>(:ar_soft_scene_form)"]
        AND_FRAG --> AND_CORE["ARCore 1.31.0 & Filament 1.21.1<br/>fox.glb / freckles.png / scene_1.jpg"]
    end

    subgraph iOS Native Layer
        IOS_BRIDGE --> IOS_MOD["ARModule.swift<br/>UIHostingController(ContentView)"]
        IOS_MOD --> IOS_VIEW["ContentView.swift & ARViewContainer<br/>SwiftUI HUD + RealityKit ARView"]
        IOS_VIEW --> IOS_ARKIT["ARKit & RealityKit<br/>Glasses.rcproject / SampleVideo2.mp4 / tgt.usdz"]
    end
```

---

## Tech Stack

- **Framework:** React Native `0.74.1`, React `18.2.0`, TypeScript `~5.3.3`
- **JS Runtime & Bundler:** Hermes (enabled on Android via `hermesEnabled=true`), Metro (`@react-native/metro-config`), Yarn `3.6.4` (`nodeLinker: node-modules`)
- **Android Native:**
  - Kotlin `1.9.22`, Java `17`
  - Google ARCore `com.google.ar:core:1.31.0`
  - Vendored Sceneform UX (`:ar_soft_scene_form`) with Filament / gltfio `1.21.1`
  - `minSdkVersion 24` / `compileSdkVersion 34` / `targetSdkVersion 34` / `buildToolsVersion 34.0.0` / `ndkVersion 26.1.10909125`
- **iOS Native:**
  - Swift `5.0`, SwiftUI, Objective-C (`RCTBridgeModule`)
  - ARKit, RealityKit, AVFoundation (`AVPlayer`)
  - Xcode deployment target `13.4` (`ARModule` & `ContentView` require **iOS 15.0+** at runtime)
  - CocoaPods (`>= 1.13, < 1.15`), Ruby `>= 2.6.10`

---

## Prerequisites

Ensure your local environment matches the [React Native Environment Setup](https://reactnative.dev/docs/environment-setup) and the native requirements below:

- **Node.js:** `>= 18`
- **Yarn:** `3.6.4` (bundled via `.yarn/releases/yarn-3.6.4.cjs`; Corepack or `yarn` CLI supported)
- **Android:**
  - JDK 17
  - Android SDK 34 (`compileSdkVersion 34`, `buildToolsVersion 34.0.0`, NDK `26.1.10909125`)
  - **Physical ARCore-compatible Android device** with *Google Play Services for AR* installed (ARCore face tracking is not supported on standard emulators without ARCore virtual scene configuration)
- **iOS (macOS only):**
  - Xcode with iOS 15.0+ SDK
  - Ruby `>= 2.6.10` and Bundler / CocoaPods (`>= 1.13, < 1.15`)
  - **Physical iOS device** (iPhone X or later / TrueDepth-equipped device running iOS 15.0+ for `ARFaceTrackingConfiguration`; ARKit camera sessions do not run in the iOS Simulator)

---

## Getting Started

### 1. Clone & Install Dependencies

```bash
git clone <repository-url>
cd ar-poc
yarn install
```

### 2. Run on Android

1. Verify `org.gradle.java.home` in [android/gradle.properties](android/gradle.properties) matches your local JDK 17 installation (see [Troubleshooting](#troubleshooting)).
2. Connect an ARCore-supported Android device with USB debugging enabled.
3. Start Metro and launch the Android build:

```bash
# Terminal 1: Start Metro bundler
yarn start

# Terminal 2: Build and install on connected Android device
yarn android
```

### 3. Run on iOS

1. Install Ruby/CocoaPods dependencies and native pods:

```bash
bundle install
cd ios && bundle exec pod install && cd ..
```

2. Open `ios/vrproject.xcworkspace` in Xcode to configure Signing & Capabilities for your physical device, or run via CLI with a connected device:

```bash
# Terminal 1: Start Metro bundler
yarn start

# Terminal 2: Build and launch on iOS
yarn ios
```

---

## Available Scripts

Defined in [package.json](package.json):

| Command | Description |
| :--- | :--- |
| `yarn start` | Starts the Metro JavaScript bundler (`react-native start`) |
| `yarn android` | Builds and installs the Android app (`react-native run-android`) |
| `yarn ios` | Builds and installs the iOS app (`react-native run-ios`) |
| `yarn lint` | Runs ESLint across the repository (`eslint .`) |
| `yarn test` | Executes the Jest test suite (`jest`) |
| `yarn clean` | Cleans Android Gradle build outputs (`cd ./android && ./gradlew clean && cd..`) |

> **Windows Note:** On Windows PowerShell/CMD, run `.\android\gradlew.bat clean` instead of `yarn clean` if `./gradlew` is not executable in your shell.

---

## Project Structure

```text
ar-poc/
├── App.tsx                                  # Root React Native component & platform AR entrypoints
├── app.json                                 # App registration metadata ("vrproject")
├── index.js                                 # React Native AppRegistry entrypoint
├── package.json                             # Dependencies, engines, and npm/yarn scripts
├── tsconfig.json                            # TypeScript configuration (@react-native/typescript-config)
├── __tests__/
│   └── App.test.tsx                         # Smoke render test
├── android/
│   ├── build.gradle                         # SDK 34, NDK 26.1.10909125, Kotlin 1.9.22 config
│   ├── gradle.properties                    # Hermes, New Arch (disabled), JVM & JDK home settings
│   ├── settings.gradle                      # Includes :app and :ar_soft_scene_form
│   ├── app/
│   │   ├── build.gradle                     # App dependencies (ARCore 1.31.0, :ar_soft_scene_form)
│   │   └── src/main/
│   │       ├── AndroidManifest.xml          # Camera, OpenGL ES 3.0, and ARCore required metadata
│   │       ├── assets/
│   │       │   ├── backgrounds/             # scene_1.jpg
│   │       │   ├── models/                  # fox.glb, dragon.glb, cube.glb, face.glb, Rabbit.glb, etc.
│   │       │   └── textures/                # freckles.png, face.png
│   │       ├── java/com/vrproject/
│   │       │   ├── MainApplication.kt       # Registers ARPackage in ReactNativeHost
│   │       │   ├── MainActivity.kt          # ReactActivity hosting "vrproject"
│   │       │   ├── ARPackage.kt             # Exposes ARViewManager as a ReactPackage ViewManager
│   │       │   └── ARViewManager.kt         # ARCore AugmentedFace + Sceneform glTF & backdrop loader
│   │       └── res/layout/arview.xml        # Native FrameLayout, camera switch & thumbnail bar layout
│   └── ar_soft_scene_form/                  # Local Sceneform UX & Filament rendering Android library
└── ios/
    ├── Podfile                              # CocoaPods configuration for vrproject
    ├── ARModule.h                           # Objective-C header for ARModule
    ├── vrproject-Bridging-Header.h          # Swift bridging header importing RCTBridgeModule.h
    ├── native_modules/ARModule/
    │   ├── ARModule.swift                   # Exposes startARSession() & presents SwiftUI ContentView
    │   ├── ARModuleBridge.m                 # RCT_EXTERN_MODULE(ARModule) bridge declaration
    │   └── ContentView.swift                # SwiftUI AR HUD & RealityKit ARViewContainer
    ├── Glasses.rcproject/                   # Reality Composer face-anchored glasses scene
    ├── PartyGlasses.rcproject/              # Additional Reality Composer glasses asset
    ├── Preview Content/                     # USDZ models (tgt.usdz, bench.usdz)
    ├── SampleVideo2.mp4                     # 360° spherical background video asset
    ├── sampleVideo.mp4                      # Alternate sample video asset
    └── vrproject/
        ├── Info.plist                       # Camera, Face ID, and ARKit device capability keys
        ├── AppDelegate.h / AppDelegate.mm   # React Native iOS app delegate
        └── PrivacyInfo.xcprivacy            # Apple privacy manifest
```

---

## Native Bridge Reference

### Android (`ARViewManager`)

Registered in [MainApplication.kt](android/app/src/main/java/com/vrproject/MainApplication.kt) via [ARPackage.kt](android/app/src/main/java/com/vrproject/ARPackage.kt) and consumed in [App.tsx](App.tsx) via `requireNativeComponent('ARViewManager')`:

- **View Manager Name:** `ARViewManager`
- **Supported Commands:**
  - `create` (`COMMAND_CREATE = 1`) — Dispatched from React Native via `UIManager.dispatchViewManagerCommand` to initialize the `ArSceneView`.
- **Rendering Pipeline ([ARViewManager.kt](android/app/src/main/java/com/vrproject/ARViewManager.kt)):**
  - Attaches `ArFrontFacingFragment` to `android.R.id.content`.
  - Sets `Renderable.RENDER_PRIORITY_FIRST` for the camera stream.
  - Asynchronously loads `models/fox.glb` (`ModelRenderable`), `textures/freckles.png` (`Texture`), and `backgrounds/scene_1.jpg` (mapped onto a `10 x 10 x 0.1` cube node positioned at `(0, 0, -4)`).
  - Tracks `AugmentedFace` updates (`TrackingState.TRACKING` / `TrackingState.STOPPED`) and attaches `AugmentedFaceNode` instances to `arSceneView.scene`.

### iOS (`ARModule`)

Declared in [ARModuleBridge.m](ios/native_modules/ARModule/ARModuleBridge.m) and implemented in [ARModule.swift](ios/native_modules/ARModule/ARModule.swift):

- **Native Module Name:** `ARModule`
- **Exported Method:** `startARSession()` — Presents `UIHostingController(rootView: ContentView())` in `.fullScreen` modal presentation on the main queue (`requiresMainQueueSetup() -> true`).
- **HUD Controls ([ContentView.swift](ios/native_modules/ARModule/ContentView.swift)):**
  - **Toggle Glasses:** Adds/removes `GlassesEntity` loaded via `Glasses.loadFace()`.
  - **Toggle Target / Body Segmentation:** Toggles `Preview Content/tgt.usdz` (`tgtEntity`) and `ARBodyTrackingConfiguration` with `.personSegmentation`.
  - **Toggle Virtual Background:** Adds/removes `backgroundEntity` (10m inverted sphere textured with looping `SampleVideo2.mp4`).
  - **Flip Camera:** Switches between front-camera `ARFaceTrackingConfiguration` and rear-camera `ARWorldTrackingConfiguration` (`.personSegmentationWithDepth`, `userFaceTrackingEnabled = true`, horizontal & vertical `planeDetection`).
  - **Capture Photo:** Renders the current `ARView` hierarchy via `UIGraphicsImageRenderer` and displays it in a SwiftUI `.sheet`.

---

## Permissions & Device Capabilities

### Android ([AndroidManifest.xml](android/app/src/main/AndroidManifest.xml))

- **Runtime Permission:** `android.permission.CAMERA` (requested on launch in `App.tsx` via `PermissionsAndroid.request`), `android.permission.INTERNET`
- **Required Hardware Features:**
  - `android.hardware.camera` (`required="true"`)
  - `android.hardware.camera.ar` (`required="true"`)
  - `android.hardware.camera.autofocus`
  - OpenGL ES `0x00030000` (3.0, required by Sceneform)
  - `com.google.ar.core.depth`
- **ARCore Metadata:** `<meta-data android:name="com.google.ar.core" android:value="required" />` (*AR Required* app — Google Play Services for AR must be present on the device).

### iOS ([Info.plist](ios/vrproject/Info.plist))

- `NSCameraUsageDescription`: Camera access for AR sessions
- `NSFaceIDUsageDescription`: Face ID / TrueDepth usage for AR face tracking
- `UIRequiredDeviceCapabilities`: `arm64`, `arkit`

---

## 3D & Media Assets

- **Android (`android/app/src/main/assets/`):**
  - **Models (`.glb`):** `fox.glb` *(active face mesh)*, `backdrop.glb`, `cube.glb`, `dargon_backdrop.glb`, `dragon.glb`, `DragonAttenuation.glb`, `face.glb`, `Rabbit.glb`, `Video.glb`
  - **Textures (`.png`):** `freckles.png` *(active face texture)*, `face.png`
  - **Backgrounds (`.jpg`):** `scene_1.jpg` *(active backdrop)*
- **iOS (`ios/`):**
  - **Reality Composer:** `Glasses.rcproject` *(active glasses)*, `PartyGlasses.rcproject`
  - **USDZ:** `Preview Content/tgt.usdz` *(active target)*, `Preview Content/bench.usdz`
  - **Video:** `SampleVideo2.mp4` *(active looping 360° background)*, `sampleVideo.mp4`

---

## Testing & Code Quality

```bash
# Run ESLint
yarn lint

# Run Jest unit tests
yarn test
```

> **Note:** [\_\_tests\_\_/App.test.tsx](__tests__/App.test.tsx) uses `react-test-renderer` to verify `<App />` mounts. Native AR sessions (`ARViewManager` / `ARModule`) require execution on physical hardware.

---

## Known Limitations & POC Notes

- **React Native New Architecture:** Disabled on Android (`newArchEnabled=false` in [android/gradle.properties](android/gradle.properties)).
- **Android Hardcoded `java.home`:** [android/gradle.properties](android/gradle.properties) specifies `org.gradle.java.home=/usr/lib/jvm/java-17-openjdk-amd64`. Update or comment out this line when building on Windows or macOS.
- **iOS Hook Order in `App.tsx`:** In [App.tsx](App.tsx), `useEffect` for `ARModule.startARSession()` is placed inside a `Platform.OS === 'ios'` conditional branch; keep this in mind if refactoring for strict React `rules-of-hooks` compliance or adding navigation screens.
- **`expo` Package:** `expo` (`^51.0.9`) is declared in `package.json`, while the native projects are configured for bare React Native CLI builds (`yarn android` / `yarn ios`).

---

## Troubleshooting

- **Gradle fails with invalid `org.gradle.java.home` on Windows/macOS:**
  - Comment out or update `org.gradle.java.home=/usr/lib/jvm/java-17-openjdk-amd64` in [android/gradle.properties](android/gradle.properties) to point to your local JDK 17 path.
- **Android app crashes or shows black camera feed:**
  - Confirm camera permission was granted and *Google Play Services for AR* is installed and up to date on a supported physical device.
- **iOS displays `"Face Tracking Unavailable"` alert:**
  - `ARFaceTrackingConfiguration.isSupported` returns `false` on the iOS Simulator and on devices without a TrueDepth front camera (requires iPhone X or later).
- **CocoaPods installation issues:**
  - Use the pinned Ruby Bundler environment (`bundle install && cd ios && bundle exec pod install`) so CocoaPods stays within `>= 1.13, < 1.15` as configured in [Gemfile](Gemfile).
