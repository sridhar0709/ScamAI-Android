# ScamAI Android

Hybrid Android client for ScamAI.

## Modes

### Offline
Runs a lightweight detector directly on the phone. It does not require a network connection.

### Online
Sends text to your configured API for the full Stage 1-6 pipeline.

## Build

The repository includes GitHub Actions. Push it to GitHub and the workflow
will build `app-debug.apk` as an artifact.

For local builds, use Android Studio or a machine with Android SDK/Gradle.

## Configure the production API

Set SCAMAI_URL in your local Gradle properties to a trusted HTTPS endpoint and rebuild. With no endpoint the switch stays disabled. Requests run on the IO dispatcher. The endpoint is public build metadata. Never embed credentials. Use synthetic text until you have verified the API and its privacy controls.

## Current scope

The first APK version provides:
- message scanning
- URL text scanning
- offline risk detection
- online API switching
- result explanations

Screenshot capture/upload UI should be connected to `/v1/analyze/screenshot`
in the next Android iteration.

