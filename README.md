<h1 align="center">Waves H Delay - Analog-Style Delay Plugin on Windows 10/11</h1>

<p align="center"><i>Waves H Delay is a delay audio plugin built around the character of classic tape and bucket-brigade echo units. It is used by mix engineers and producers who want tempo-locked repeats that sit naturally in a track, and by vocalists tracking in the studio who need a usable cue echo.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-4c9a2a?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Waves H Delay on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sureshferreira51.github.io/waves-h-delay/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Waves H Delay

Waves H Delay is a delay effect plugin from Waves Audio, the long-running audio software house known for its studio mixing and mastering tools. It belongs to the family of analog-style delay processors, and what separates it from clean digital delays is that the repeats are shaped by resonant filtering and a touch of coloration rather than copied back exactly as they arrived. Where a plain delay plugin hands you a copy of the signal, H Delay hands you an echo with a voice of its own.

The plugin was built for the everyday work of a Windows recording studio: mixing sessions in a DAW, tracking vocals or guitars with a delay in the monitor path, and adding space to a dry stem without drowning it. It loads as a standard VST or AAX plugin inside whatever host the user already runs, so it sits alongside their EQs, compressors and reverbs rather than replacing anything. Projects arrive as sessions, stems or raw multitracks, and H Delay lives on an insert or a send where the engineer decides it should go.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core, SSE2 | Quad-core or better |
| RAM | 4 GB | 8 GB or more |
| GPU or network | Any display adapter; internet needed for license activation | Internet connection for updates and license management |
| Storage | 500 MB free for plugin and presets | 1 GB free on a fast drive |
| Host | VST3 or AAX compatible DAW | 64-bit DAW with VST3 support |

## What It Does

* Generates echoes that can be locked to the host tempo or set freely in milliseconds.
* Filters the repeats with a resonant tone control so the tail darkens or brightens as it decays.
* Blends the delayed signal against the dry signal with a single wet/dry mix control.
* Spreads the echo across the stereo field so repeats land wider than the source.
* Saves and recalls presets inside its own browser, independent of the host session.
* Runs as a plugin insert on individual tracks or as a send effect on a bus.
* Reports latency to the host so delay compensation keeps the mix aligned.

## Why It's Useful

A clean digital delay is honest to a fault. Every repeat is an exact copy, and after three or four of them the ear starts to hear a machine. H Delay colors each pass, so a snare hit becomes a short rhythmic smear instead of a stack of identical clicks. That difference is what makes a delay disappear into a mix rather than sit on top of it.

Tempo-synced delay times save a surprising amount of time during a session. Instead of calculating milliseconds by hand for each song tempo, the engineer picks a note value and the echo lands on the grid. When the client asks for the delay to feel faster or slower, one control moves it, and nothing else in the session has to be recalculated.

Vocal tracking is the other place it earns its keep. A singer wearing headphones needs to hear themselves with some space, or the performance comes out flat and pitchy. Dropping H Delay on a cue send gives them a repeat they can perform against, with the mix control set low enough that it never masks the dry voice. Because it is a plugin and not a hardware box, the same setting can be recalled the next morning.

## Getting Started

1. Run the Waves installer and complete the install, then open the Waves Central application and activate the H Delay license to your machine or to a USB drive.
2. Launch your DAW and rescan plugins if it does not pick up new installs automatically, then confirm H Delay appears under the Waves or VST3 category.
3. Insert H Delay on a track or a send bus, and set the delay time source to sync so the repeats follow the session tempo.
4. Dial the mix control to roughly a quarter wet while you get the feel, then adjust the filter until the repeats sit behind the dry signal.
5. Bypass and unbypass the plugin a few times to compare, and save the result as a preset once it sounds right.

## Common Tasks

**Add a tempo-locked echo to a vocal.** Insert H Delay on the vocal track, switch the delay time to sync, choose a dotted eighth, and pull the mix back until the words stay intelligible. Roll off the high end of the repeats so they do not compete with the consonants.

**Create a wide stereo slap for guitars.** Set a short free-running delay time around 90 ms, open the stereo spread control, and pan the source slightly off center. The two repeats will land on opposite sides and open up a narrow double.

**Set up a headphone cue for tracking.** Put H Delay on a send bus fed from the vocal mic, set the mix high on the bus but keep the send level modest, and route only that bus to the singer's monitor mix. The dry signal stays clean in the control room.

**Darken a delay tail on a snare.** Increase the resonant filter amount and lower its cutoff until the repeats lose their top end after the first pass. This keeps the snare crack intact while the echo decays into the background.

## FAQ

### Does H Delay run inside any Windows DAW?

It loads as a VST3 or AAX plugin, so it works in hosts that support those formats, including Pro Tools, Cubase, Studio One, Reaper and Ableton Live. Check your DAW's plugin format support before buying.

### Can the delay time follow the song tempo instead of being set by hand?

Yes. The delay time section has a sync mode that reads the host tempo and lets you choose note values such as quarter, eighth or dotted eighth. Free mode is still available when you want a time that does not line up with the grid.

### What does the resonant filter actually change?

The filter sits in the feedback path, so each repeat passes through it again. Raising resonance emphasizes a band around the cutoff and gives the tail a slight ringing quality, while lowering the cutoff makes the echoes progressively darker.

### Does it add latency that will throw off my mix?

The plugin reports its processing delay to the host, and most DAWs compensate automatically. If you are running it on an auxiliary bus in a host without delay compensation, check the alignment against the dry track before printing.

## Notes

Waves, H Delay and Waves Central are trademarks or registered trademarks of Waves Audio Ltd. This page is an independent description of the product for Windows users and is not published by or affiliated with Waves Audio.