<div align="center">

# KAIRO
### Your voice. Your assistant. Your personal space.

A voice-first Android assistant built with Kotlin.

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Built_with-Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Status](https://img.shields.io/badge/Status-In_development-orange)

</div>

---

## Meet Kairo

Kairo is my personal Android AI assistant project, designed to
make everyday phone interactions more natural through voice.

It combines wake-word activation, Gemini-powered conversations,
phone actions, reminders and a local file vault.

<h2 align="center">Explore Kairo</h2>

<p align="center">
  Voice dashboard · Voice controls · Personal file vault
</p>

<p align="center">
  <img src="./kairo-dashboard.jpg" width="240" alt="Kairo dashboard">
  <img src="./kairo-voice.jpg" width="240" alt="Kairo voice controls">
  <img src="./kairo-vault.jpg" width="240" alt="Kairo personal file vault">
</p>

## Features

- **Voice activation** — start a conversation with “Hey Kairo”.
- **AI conversations** — spoken responses using Gemini Live.
- **Phone interaction** — tools for supported app and screen actions.
- **Reminders** — local notifications with saved reminder schedules.
- **Conversation history** — saved conversations and memory retrieval.
- **My Files vault** — organise documents, images and certificates.
- **Partial filename search** — find indexed files using short clues.
- **File management** — rename, move, preview, export and delete saved copies.
- **Voice controls** — speak, stop playback and test the speaker.

## My Files

Create folders for certificates, college notes or important documents.

Connect an accessible phone folder, search for a file and save a
copy into Kairo. Each folder has its own view and management controls.

Original phone files remain unchanged. Android permissions are
required to access source files.

## Technology

| Area | Technology |
|---|---|
| Android application | Kotlin |
| Online voice conversations | Gemini Live API |
| Offline speech recognition | Vosk |
| Local storage | SQLite |
| Background file jobs | Android WorkManager |
| In-app vault interface | HTML, CSS and JavaScript in WebView |

## Download the source

[Download Kairo 2.3.3 source](./KairoAndroid_2.3.3_Voice_Vault_Source.zip)

This download contains source code, not an installable APK.

## Getting started

1. Download and extract the source ZIP.
2. Open the KairoAndroid folder in Android Studio.
3. Follow START_HERE.md to build the application.
4. Enter your own Gemini API key through the app’s setup.
5. Grant the permissions needed for the features you use.

API availability and quotas depend on your Google project.
Do not publish your API key or signing keys.

## Development status

Kairo is an experimental personal project under active development.

Version 2.3.3 passed 52 automated tests and built successfully.
These checks do not replace testing on a physical Android phone.

Areas still needing device testing include:
- Spoken interruption and echo handling.
- Voice quality and Bluetooth routing.
- Background wake reliability.
- Device-specific accessibility behaviour.

Typed chat is not included in this version.

## What I’m improving

- More reliable voice interruption.
- Smoother audio playback.
- Clearer feedback when an action fails.
- Better compatibility across Android devices.

## About the project

Created by **Priyanshu Borkar** as a hands-on exploration of
Android development, voice interfaces and AI-assisted automation.

Built and iterated with AI-assisted development tools.
