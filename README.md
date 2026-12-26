<img src="images/logo.svg" width="96" alt="OWN Music logo">

# OWN Music

A music player for Android that sends untouched ("bit-perfect") sound to a USB DAC, and carries on by itself if the plug moves.

OWN Music is a modified version of **[Shift](https://github.com/isaiahscape/shift)**, an open-source music player under the GPL-3.0 licence.

> **Status:** version 1.7 is finished and works on my phone. **This repository has the documentation and version history. The app and its source code are not published here yet.** When the app is shared, its full source code will be shared with it under GPL-3.0, as Shift's licence requires.

## Who made this
The changes and the new USB audio engine were written by **Claude**, an AI assistant by Anthropic. The player's interface and many of its features come from **Shift** and its contributors. **My part:** the idea and requirements, choosing the base app, logo and animations, testing versions on my phone with my own DAC, reporting drops and bugs, and deciding which features to keep or remove.

## Why
Android normally mixes and can resample the sound before it reaches a USB DAC. Another player's exclusive mode avoids that, but on my phone it disconnected whenever the plug moved while I was walking. A test also showed that my phone offers no built-in bit-perfect mode. So the app got its own USB driver, with reconnecting as a main feature.

## What was added to Shift
- **Exclusive USB output:** its own USB Audio Class driver, written in C, sends the song's samples to the DAC at the song's own sample rate
- **Auto-reconnect:** if the DAC drops, the song waits and continues from the same place
- **Exclusive / Android switch:** bit-perfect output, or normal sound shared with other apps
- **DAC hardware volume**
- **Live DAC status:** connection, output format, drops and recoveries
- **Library Cleanup:** joins albums split by messy tags and shows duplicate songs once, playing the best copy. Optional check with MusicBrainz. The music files are never changed
- **Motion & effects:** a live DAC pill, a record that slows down on pause and an edge glow that follows the music
- **First-run setup, and simple or advanced settings**

## What was removed
Shift's own USB driver, Automix, Listen Together, Discord status, add-ons, the Wear OS bridge and the in-app updater. The app went from 36.4 MB to 15.9 MB.

## How the sound travels
![Exclusive mode skips the Android mixer](images/ownmusic-path.jpg)

## Tested with
| Part | Model |
|---|---|
| Phone | CMF Phone 2 Pro, Android 16 |
| USB DAC | JCally JM6 Pro (CX31993 + MAX97220) |
| Earphones | CCA CRA |

It has not been tested with other phones or DACs.

## Known limits
- In exclusive mode, other apps can't use the DAC. Switch to Android mode or replug the DAC to share it.
- In exclusive mode the sound can start loud. Check the volume before putting earphones in.

## Built with
Kotlin · Jetpack Compose · Media3 · FFmpeg · C (USB Audio Class)

## Licence and credits
- Based on [Shift](https://github.com/isaiahscape/shift), GPL-3.0. OWN Music is under the same licence.
- Media3 (Apache License 2.0) and FFmpeg, under their own licences.

Full version history: [CHANGELOG.md](CHANGELOG.md)

## Author
Amit Kumar Dey, EEE, CUET · [Website](https://amitkumardey138.github.io/#projects/own-music) · [LinkedIn](https://www.linkedin.com/in/amitkumardey138)
