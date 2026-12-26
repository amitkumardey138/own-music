# 1. Features

This page describes what OWN Music 1.7 adds to [Shift](https://github.com/isaiahscape/shift). The player's interface and many other features come from Shift itself.

## Sound

### Exclusive or Android mode

| | Exclusive mode | Android mode |
|---|---|---|
| **Good for** | Listening to music only | Hearing other apps too |
| **Sound path** | The app's own USB driver | The normal Android path |
| **Sample rate** | The song's own rate | Set by Android |
| **Other apps on the DAC** | Not possible | Possible |

Since 1.5, the switch to exclusive mode happens straight away, even while a song is playing.

> [!WARNING]
> In exclusive mode the sound can start loud. Check the volume before putting earphones in.

### Auto-reconnect

A small movement of the plug can disconnect a DAC for a moment. When that happens the song waits, then continues from the same place. [See the steps](02-how-it-works.md#what-happens-when-the-plug-moves).

### DAC hardware volume

The app can use the volume control inside the DAC. [Why that matters](02-how-it-works.md#why-hardware-volume-helps).

### Live DAC status

The app shows the DAC's connection, output format, drops and recoveries. There is also a DAC card on the home screen.

## Library Cleanup

| Problem | What the app does |
|---|---|
| One album appears as several, because its tags are messy | Joins the parts into one album |
| The same song appears more than once | Shows it once and plays the best copy |

The best copy is chosen in this order: 24-bit FLAC, 16-bit FLAC, then MP3.

An optional check with MusicBrainz, a public music database, is also available. **The music files are never changed.**

## Look and motion

- **DAC pill:** a small live display that reacts as soon as the DAC is plugged in
- **Record:** slows down when you pause
- **Edge glow:** a liquid glow that follows the music

The "Motion & effects" setting is for these animations. There is also a Style menu.

## Setup and settings

- **First-run setup** when the app is opened for the first time
- **Simple or advanced settings**, so you can choose how much detail you see

## Not in this version

| Feature | What happened |
|---|---|
| Shift's own USB driver | Removed, as the app has its own |
| Automix, Listen Together, Discord status, add-ons, Wear OS bridge, in-app updater | Part of Shift, but removed in OWN Music |
| Import from link | Added in 1.3, removed in 1.4 |
| Sharing the DAC with other apps | Tried in 1.6, then withdrawn |

---

Previous: [Docs index](README.md) · Next: [How it works](02-how-it-works.md)
