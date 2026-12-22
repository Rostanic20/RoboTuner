# RoboTuner

A guitar tuner for Android. Play a string and the gauge shows how far off it is, in cents, and which way to turn the peg.

<p>
  <img src="docs/tuner.png" alt="The tuner listening for a string" width="250">
  <img src="docs/tunings.png" alt="Choosing a tuning" width="250">
  <img src="docs/settings.png" alt="Reference pitch, tolerance and note names" width="250">
</p>

## Features

- Finds the string you are playing on its own, or locks to one you tap
- Six tunings: standard, drop D, half step down, DADGAD, open G and open D
- Reference pitch (A4) from 432 to 446 Hz
- In-tune tolerance of 1, 2, 3 or 5 cents, with a vibration when you reach it
- Sharps or flats for note names

## How it works

1. The microphone is read at 44.1 kHz, using the phone's unprocessed audio source where there is one.
2. A 30 Hz high-pass filter removes DC offset and rumble without touching the low E string.
3. The [YIN](https://doi.org/10.1121/1.1458024) algorithm finds the pitch in a sliding window, with parabolic interpolation for precision below one sample.
4. A tracker takes the median of the last readings, so an octave glitch or a noisy frame does not move the needle. A new string has to be confirmed by three matching readings.

The unit tests run this pipeline on synthesized strings with a weak fundamental, the case where tuners tend to jump an octave, and require every string to read within half a cent.

## Tech

Kotlin, Jetpack Compose, Coroutines and Flow. The pitch detection is written from scratch, with no audio library.

## Building

Needs JDK 21 and Android 7.0 (API 24) or newer on the device.

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```
