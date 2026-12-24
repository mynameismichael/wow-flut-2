# Wow & Flutter

An Audio Unit effect for macOS that moves pitch the way an unsteady tape transport does, with optional noise, saturation and roll-off.

**Current version: 2.0 beta 1**, for Apple silicon Macs on macOS 15 or later.

[Download it from Releases](../../releases). The release notes cover installation, every control and the known issues.

This repository is for downloads and issue reports. The source code is not published, so the "Source code" archives that GitHub attaches to each release contain only this page.

# Wow & Flutter 2.0 beta 1

An Audio Unit effect for macOS that moves pitch the way an unsteady tape transport does, with optional noise, saturation and roll-off. Version 2.0 brings the 2012 original to Apple silicon and adds eight new controls.

This is a beta. Save your session before you try it.

## Requirements

- A Mac with Apple silicon. There is no Intel build.
- macOS 15 or later.
- A host that loads Audio Units. It has been run in Ableton Live Lite 12.3.6.

## What's new

- **Runs natively on Apple silicon**, rebuilt on Apple's AudioUnitSDK.
- **Less regular movement.** Each swing varies slightly in depth, the pitch drifts slowly at random, and loud passages push the wow a little deeper.
- **Two kinds of wow.** Legacy Warp keeps the original's oscillator. Turning it off gives a continuous cycle that slows slightly on loud passages.
- **Worn mode**, for a transport in poorer condition.
- **Tape noise**, with controls for its level, its top end and whether it wobbles with the music.
- **Saturation and Degrade**, for harmonics and a duller, older sound.

## Controls

| Control | Range (default) | What it does |
|---|---|---|
| Wow Rate | 0.5–6 Hz (1.2 Hz) | Speed of the pitch movement. As in the original, it sweeps at half the rate shown. |
| Wow Amount | 0–100% (50%) | Depth of the pitch movement. |
| Legacy Warp | On/off (on) | On: the original's oscillator, which reverses direction every two seconds. Off: a continuous cycle, shallower at rates above 1.5 Hz. |
| Worn | On/off (off) | More uneven swings, deeper drift, a stronger reaction to loud passages and a brief catch every six seconds or so. |
| Saturation | 0–100% (0%) | Asymmetric soft clipping, blended with the clean signal. |
| Degrade | On/off (off) | Soft saturation with a gentle treble roll-off from about 3 kHz. |
| Noise Trim | 0–100% (90%) | Turns the noise down: 0% is loudest and 100% is off. The noise rises and falls with the input. |
| Integrate Noise | On/off (on) | On: noise goes in before the saturation and wow, so it moves with the music. Off: noise is added afterwards. |
| De-Hiss | 0–100% (0%) | Softens the top end of the noise only. |
| De-Hum | 0–100% (0%) | A gentle low cut on the whole signal, music included, reaching about 290 Hz at 100%. |

The slight grit in the pitch movement is deliberate. As in the original, the delay steps in whole samples.

## Fixed

- The original reserved 15 seconds of delay memory per channel where it needed 15 milliseconds. It now reserves the right amount.

## Known issues

- **Best at 44.1 kHz or higher.** At very low sample rates, high Wow Amount settings flatten out.
- **Noise is on by default** and carries on when the input is silent. Set Noise Trim to 100% to turn it off.
- **Legacy Warp is not an exact copy of the original.** It uses the same oscillator, but the new variation, drift and response to loud passages still apply.
- **Wow is shallower at higher sample rates.** The same setting moves pitch about half as far at 96 kHz as at 48 kHz.
- **Some changes can click during playback:** Wow Amount at any time, and Wow Rate when Legacy Warp is on.
- **With Legacy Warp off, left and right can drift apart.** Each channel reacts to its own level, so stereo material gradually falls out of step.
- **Saturation makes quiet material louder**, by up to about 11 dB at 100%, or 14 dB with Degrade on. Check your output level.
- **A short delay is not reported to the host.** It averages about 2 ms at the default settings, so blending with a dry copy will sound comb-filtered.

## Install

1. Unzip the download and move `WowFlut.component` to `~/Library/Audio/Plug-Ins/Components/`.
2. The beta is not notarised by Apple, so macOS blocks it after download. If you got it from this page, clear the block in Terminal:

   ```
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/WowFlut.component
   ```

3. Restart your host and rescan plug-ins. It appears as **Wow & Flutter**, by **mynameismichael**.

To remove it, delete `WowFlut.component` from the same folder.

## Reporting problems

Open an issue in this repository. Please include your Mac model, macOS version, host, sample rate and plug-in settings.

---

© 2012–2026 mynameismichael. All rights reserved. Includes code from Apple's AudioUnitSDK, used under the Apache License 2.0. The licence is in the download.
