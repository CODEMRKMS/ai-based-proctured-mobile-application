# AI Based Proctured Mobile Application

An Android application focused on a distinctive frequency-based detection flow for two phones, combined with vision and device-side processing features that make the app more than a simple detector.

This repository currently contains the unpacked application contents and resources. It is useful for analysis, documentation, and rebuilding the project structure from the extracted package.

## What Makes It Interesting

The core idea behind the app is simple to explain but unusual in practice: it uses frequency-based detection to distinguish or coordinate between two phones, then layers additional mobile vision and backend features around that signal. That gives the project a stronger identity than a standard camera or sensor demo.

## Key Features

- Frequency-based detection logic for two phones.
- Android vision pipeline with bundled face-detection models.
- Camera and image-processing support for live mobile workflows.
- Firebase-related components for app data, analytics, or synchronization.
- Native libraries for multiple Android architectures.
- Prepackaged ML and utility assets for on-device inference.
- Decompiled and resource-rich structure that is useful for inspection and reverse engineering.

## Feature Highlights

### 1. Two-Phone Frequency Detection

The standout feature is the frequency-driven detection flow designed around two phones. This can be used for pairing, proximity-based interaction, identity verification, or signal-based coordination depending on how the app is wired.

### 2. Vision and Face Detection

The repository includes bundled models and Android resources related to face detection and image handling, suggesting a mobile vision stack that complements the frequency layer.

### 3. On-Device Assets

Model files, native shared libraries, and framework resources are already packaged in the project, which means the app is built to operate with local assets instead of relying only on remote services.

### 4. Multi-Architecture Support

Native binaries are present for `arm64-v8a`, `armeabi-v7a`, `x86`, and `x86_64`, which helps the app run across a wide range of Android devices and emulators.

## Repository Contents

- `AndroidManifest.xml` and Android resource tables.
- `assets/models_bundled/` with bundled ML models.
- `lib/` with native libraries for multiple ABIs.
- `res/` with a large set of Android UI and framework resources.
- `META-INF/`, `kotlin/`, and property files from the packaged app.

## Best Fit Use Cases

- Frequency-based phone pairing or recognition.
- Two-device verification flows.
- Mobile research prototypes combining signal detection and computer vision.
- Reverse engineering or archival of an Android app package.

## Current State

This repo is currently the extracted application package, not a clean source-code Android Studio project. If you want, it can be turned into a more presentable project with added documentation, screenshots, and a reconstruction plan.

## Suggested Next Steps

1. Add a clean `README` badge section and short project summary.
2. Add a `.gitignore` tuned for Android source reconstruction.
3. Recover or rebuild the source tree if the original app code is available.
4. Add screenshots or a flow diagram showing the two-phone frequency detection path.
