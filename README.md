# Bobbes Recorder

**A personal audio recorder and organizer for Android.**

Record audio, sort it into a hierarchical topic tree, mark moments, and play it back — entirely on-device, with no accounts, no cloud, and no tracking.

> Bobbes Recorder is a modified version of [SoundTree Recorder](https://github.com/CodeMarbles/SoundTree) by CodeMarbles, based on v0.10.28.
> Modified 2026-12-27: new name and app ID, and restore support for SoundTree backups.
> Licensed under [GPL-3.0](LICENSE).

---

## Screenshots (from SoundTree v0.9.19)

| Record                                                                                     | Listen                                                                               | Widgets                                                                                 | Recordings                                                                                   |
|--------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| ![Recording screen](fastlane/metadata/android/en-US/images/phoneScreenshots/01_record.png) | ![Listen tab](fastlane/metadata/android/en-US/images/phoneScreenshots/02_listen.png) | ![Widgets](fastlane/metadata/android/en-US/images/phoneScreenshots/03_widgets.png) | ![All Recordings](fastlane/metadata/android/en-US/images/phoneScreenshots/04_recordings.png) |

| Topics                                                                                | Topic Details                                                                                 | Storage                                                                            | Backup                                                                            |
|---------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| ![Topics list](fastlane/metadata/android/en-US/images/phoneScreenshots/05_topics.png) | ![Topic Details](fastlane/metadata/android/en-US/images/phoneScreenshots/06_topicdetails.png) | ![Storage](fastlane/metadata/android/en-US/images/phoneScreenshots/07_storage.png) | ![Backups](fastlane/metadata/android/en-US/images/phoneScreenshots/08_backup.png) |

---

## What it does

- **Record** with a live scrolling waveform, pause/resume, save from the notification, and drop timestamp marks on moments worth revisiting
- **Organize** into a nested topic tree — as deep as you need, with an inbox for anything unsorted
- **Play back** with variable speed, configurable skip buttons, and automatic resume position
- **Back up** to a USB drive on connect — no subscription, no cloud
- **No network permission** — your recordings never leave your device

---

## Building from Source

**Requirements:** Android SDK 37 · JDK 17

```bash
git clone https://github.com/Nashi1337/BobbesRecorder
cd BobbesRecorder
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

---

## License

Bobbes Recorder is free software, licensed under the [GNU General Public License v3.0](LICENSE). The original SoundTree code is by CodeMarbles.