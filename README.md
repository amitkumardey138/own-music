<img src="assets/banner.png" alt="OWN Music banner: a bit-perfect USB DAC music player for Android, based on Shift">

# OWN Music

**An Android music player that sends untouched ("bit-perfect") sound to a USB DAC, and carries on by itself if the plug moves.**

OWN Music is a modified version of **[Shift](https://github.com/isaiahscape/shift)**, an open-source music player under **GPL-3.0**.
The new code was written by **Claude**, an AI assistant by Anthropic. The idea, decisions and phone testing are mine ([details](#who-made-this)).

<p>
<a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-1.7-4A5578?style=flat&labelColor=151A30" alt="Version 1.7"></a>
<img src="https://img.shields.io/badge/platform-Android-4A5578?style=flat&labelColor=151A30" alt="Platform: Android">
<a href="docs/05-licence-and-credits.md"><img src="https://img.shields.io/badge/licence-GPL--3.0-4A5578?style=flat&labelColor=151A30" alt="Licence: GPL-3.0"></a>
<a href="#who-made-this"><img src="https://img.shields.io/badge/AI--assisted-new_code_by_Claude-4A5578?style=flat&labelColor=151A30" alt="AI-assisted: new code by Claude"></a>
</p>

[Features](#features) · [Sound path](#how-the-sound-travels) · [Changes from Shift](#changes-from-shift) · [Tested with](#tested-with) · [Known limits](#known-limits) · [Versions](#versions) · [Docs](#documentation)

> [!NOTE]
> **Status:** version 1.7 is finished and works on my phone. **The app and its source code are not here yet.** This repository has the documentation and version history. When the app is shared, its full source code will be shared with it under GPL-3.0.

## Who made this

| Who | What |
|---|---|
| **Claude** (Anthropic AI) | Wrote the changes and the new USB audio engine |
| **Shift** and its contributors | Made the base app: the player's interface and many of its features |
| **Amit Kumar Dey** (me) | Had the idea, set the requirements, chose the base app, logo and animations, tested on my phone with my own DAC, reported drops and bugs, and decided what to keep or remove |

## Why

Android normally mixes the sound, and can resample it, before it reaches a USB DAC. Another player's exclusive mode avoids that, but on my phone it disconnected whenever the plug moved while I was walking. A test also showed that my phone has no built-in bit-perfect mode.

So the app got its own USB driver, with reconnecting as a main feature.

## Features

| Feature | In short |
|---|---|
| **Exclusive USB output** | Its own driver sends each song to the DAC at the song's own sample rate |
| **Auto-reconnect** | If the DAC drops, the song waits and then continues |
| **Two sound modes** | Exclusive for bit-perfect sound, Android for sharing with other apps |
| **DAC controls** | Hardware volume and live connection status |
| **Library Cleanup** | Joins split albums and shows duplicate songs once |
| **Motion & effects** | Animations that follow the DAC and the music |

[See every feature explained](docs/01-features.md)

## How the sound travels

<img src="assets/01-sound-path.png" alt="Two sound paths. Exclusive mode: song, OWN USB driver, USB DAC, with the same samples and rate. Android mode: song, Android mixer, USB DAC, mixed and can be resampled.">

Exclusive mode skips the Android mixer. New to DACs and sample rates? [Start here](docs/02-how-it-works.md).

### If the plug moves

<img src="assets/02-auto-reconnect.png" alt="Auto-reconnect: a song is playing, the DAC drops, the song waits, the DAC comes back and the song continues from the same place.">

The song waits, then continues from the same place.

### Library Cleanup

<img src="assets/03-library-cleanup.png" alt="Library Cleanup: an album split by messy tags becomes one album, and duplicate songs are shown once. The music files are not changed.">

Only the view inside the app changes. **The music files are never changed.**

## Changes from Shift

**Added:** the features in the table above, first-run setup, and simple or advanced settings.

**Removed:** Shift's own USB driver, Automix, Listen Together, Discord status, add-ons, the Wear OS bridge and the in-app updater.

The app went from **36.4 MB to 15.9 MB**.

**Built with:** Kotlin, Jetpack Compose, Media3, FFmpeg and C (USB Audio Class).

## Tested with

| Part | Model |
|---|---|
| Phone | CMF Phone 2 Pro, Android 16 |
| USB DAC | JCally JM6 Pro (CX31993 + MAX97220) |
| Earphones | CCA CRA |

It has not been tested with other phones or DACs. [More about testing](docs/03-testing.md)

## Known limits

> [!WARNING]
> **Protect your hearing.** In exclusive mode the sound can start loud. Check the volume **before** putting earphones in.

- In exclusive mode, other apps can't use the DAC. Switch to Android mode or replug the DAC to share it.

## Versions

<img src="assets/04-version-timeline.png" alt="OWN Music version timeline, from the 0.1 test app to version 1.7. Versions 1.6 to 1.6.2 are marked withdrawn.">

It began as a USB driver test app (0.1 to 0.4) and was rebuilt on Shift in 1.0. Version 1.7 is the current one, with the same code as 1.5. Versions 1.6 to 1.6.2 were withdrawn.

[Read the full changelog](CHANGELOG.md)

## Coming with the first release

Nothing can be downloaded yet. The plan for the first release is:

- The Android app file (APK), with a SHA-256 checksum
- The full source code
- The GPL-3.0 licence file

[How versions and releases work](docs/04-versioning-and-releases.md)

## Documentation

1. [Features](docs/01-features.md): what each part of the app does
2. [How it works](docs/02-how-it-works.md): DACs, sample rates and bit-perfect sound in plain words
3. [Testing](docs/03-testing.md): what was tested, and what was not
4. [Versioning and releases](docs/04-versioning-and-releases.md): version numbers and release files
5. [Licence and credits](docs/05-licence-and-credits.md): GPL-3.0, Shift and the libraries used

## Credits

- **[Shift](https://github.com/isaiahscape/shift)** and its contributors, for the app this one is built on. OWN Music is under the same licence, GPL-3.0.
- **Claude** by Anthropic, which wrote the changes and the USB audio engine.
- **Media3** (Apache License 2.0) and **FFmpeg** (its own licence).

## Author

**Amit Kumar Dey**, final-year EEE student, CUET, Bangladesh

[Website](https://amitkumardey138.github.io/#projects/own-music) · [LinkedIn](https://www.linkedin.com/in/amitkumardey138)
