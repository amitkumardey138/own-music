# 3. Testing

OWN Music was tested by one person, Amit, on his own phone with his own DAC. Claude wrote the changes. Amit tried versions, reported drops and bugs, and decided what to keep.

## Test setup

| Part | Model |
|---|---|
| Phone | CMF Phone 2 Pro |
| System | Android 16 |
| USB DAC | JCally JM6 Pro (CX31993 + MAX97220) |
| Earphones | CCA CRA |

## The problem to solve

With another player's exclusive mode, the DAC disconnected whenever the plug moved while walking. This everyday problem is why auto-reconnect became a main feature.

## How testing shaped the app

| Version | What was tried | What followed |
|---|---|---|
| 0.1 to 0.4 | A small test app for the USB driver and auto-reconnect, with a drops report | The player was then built on Shift, in 1.0 |
| 1.3 | Import from link | Removed in 1.4 |
| 1.6 to 1.6.2 | Sharing the DAC with other apps | Not worth it in daily use, so it was withdrawn. Version 1.7 went back to the 1.5 code |

## What has not been tested

- Other phones
- Other USB DACs
- Android versions other than 16

It may work differently on them, or not at all. This repository also has no lab measurements or benchmarks, so please don't read these pages as proof of sound quality.

## Safety when testing

> [!WARNING]
> In exclusive mode the sound can start loud. Check the volume before putting earphones in. Take extra care with a DAC or earphones you have not used with the app before.

## Reporting a problem later

The app is not published yet, so there is nothing to test today. After the first release, these details will make a report useful:

- App version
- Phone model and Android version
- DAC model
- Exclusive or Android mode
- What happened, and what you were doing just before it

---

Previous: [How it works](02-how-it-works.md) · Next: [Versioning and releases](04-versioning-and-releases.md)
