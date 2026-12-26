# 2. How it works

This page starts with the basic ideas, then shows what OWN Music does with them.

## The basic ideas

### USB DAC

Music on a phone is stored as numbers. Earphones need an electrical signal. A **DAC** (digital-to-analogue converter) turns the numbers into that signal. A **USB DAC** is a separate one that plugs into the phone's USB port.

### Sample rate

Digital sound is a long list of measurements called **samples**. The **sample rate** says how many there are each second. At 44.1 kHz, there are 44,100 samples per second for each channel (left and right).

### Resampling

If a song is at one rate and the output runs at another, the samples have to be recalculated. This is **resampling**. For example, a 44.1 kHz song played through a 48 kHz output needs new sample values.

### Bit-perfect

Playback is **bit-perfect** when the DAC receives exactly the samples that came out of the song file, with no mixing, resampling or volume change on the way.

It means the sound data is unchanged. It does not make a low-quality file better, and it does not promise that you will hear a difference.

## The two paths in OWN Music

<img src="../assets/01-sound-path.png" alt="Two sound paths. Exclusive mode: song, OWN USB driver, USB DAC, with the same samples and rate. Android mode: song, Android mixer, USB DAC, mixed and can be resampled.">

Both paths begin the same way: the song file is decoded into raw samples. Then they differ.

- **Android mode:** the samples go to the Android mixer, which joins the sounds of all apps. Android sets the rate, so the song can be resampled.
- **Exclusive mode:** the samples go to the app's own USB driver, which sends them to the DAC at the song's own sample rate. Nothing else is mixed in, so other apps can't use the DAC at that time.

The driver is written in C and uses **USB Audio Class**, the common standard for sound devices on USB.

### Why hardware volume helps

Lowering the volume in software changes the sample values. A volume control inside the DAC does its work after the samples arrive, so they can be sent unchanged. OWN Music supports the DAC's hardware volume.

## What happens when the plug moves

<img src="../assets/02-auto-reconnect.png" alt="Auto-reconnect steps: playing, DAC drops, song waits, DAC returns, song continues from the same place.">

1. A song is playing through the DAC.
2. The plug moves and the DAC drops.
3. The song waits.
4. The DAC comes back and the song continues from the same place.

The live DAC status shows the drops and recoveries.

## Why a custom driver was needed

A test showed that the phone used for this project has no built-in bit-perfect mode. Another player's exclusive mode worked around that, but it disconnected whenever the plug moved. A driver inside the app made it possible to handle both problems together.

---

Previous: [Features](01-features.md) · Next: [Testing](03-testing.md)
