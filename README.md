# Smelter

A synthesizer plug-in (VST3) that looks like hot metal, goes deep, and lets an AI assistant work on the sound together with you.

https://github.com/user-attachments/assets/be7d8401-1990-43d9-a875-917dac98c4cc

**[Download](https://github.com/smeltersynth/smelter/releases/latest)** for Windows and Mac. Version 0.1 is free: no account, no copy protection, no telemetry.

> Version 0.1 is young. It is used in Ableton Live 12.4 on Windows 11. The Mac version is built and checked by machines, but nobody has played it in a music program yet. On Linux the window used to crash; that is fixed and checked by machines, but there is no download until somebody has tried it on a real desktop. **[Tell us where it runs](https://github.com/smeltersynth/smelter/issues/new?template=runs.yml)**, that helps most right now.

![The sound page of Smelter: three oscillators, two filters, envelopes, LFOs, and the output drawn as glowing metal](docs/sound.png)

## What is in it

- **Three oscillators**, each a wavetable (44 built in, or any WAV file), an analogue wave or a cloud of grains from a recording. Two of 19 warps at a time bend each one: sync, fold, FM and ring modulation from its neighbours, hollow, formant and more.
- **Strike:** a struck object (steel bar, plate, bell, anvil, glass, pipe, wood, spring) for the first milliseconds of a sound. Plus a sub and coloured noise.
- **Two filters** with 18 types, from clean slopes to ladder, acid, combs, vowels and a steel body. Side by side or one into the other.
- **Everything can move everything.** Four envelopes, six LFOs you draw by hand, velocity, pressure, eight macros and more: 30 sources. Drag one onto a knob. A coloured ring shows how far it moves and a dot where it is right now.
- **Nine effects** in any order: drive, a three-band press, EQ, chorus, swirl, frequency shift, delay, reverb and space.
- **Blackout:** the whole sound dives and is gone, by a button or by itself every few bars. For the hole before a drop.
- **An arpeggiator and a pattern** of 16 steps with velocity, shift and ties.
- **45 sounds** to start from, every one with named macros and a line about what it is good for. [Yours can be the next one](CONTRIBUTING.md#send-a-sound).
- **The Forge:** relatives of a sound by chance, children of two sounds, and a search that tries thousands of settings to come close to a recording of one note.
- **Undo for everything**, and a journal that says who changed what and why.

| ![Effects](docs/effects.png) | ![Matrix](docs/matrix.png) |
|---|---|

## Hear it

Short videos, sound on. Everything you hear in them is Smelter.

| [![One knob goes from calm to "ok stop"](docs/short-anger.jpg)](https://www.youtube.com/shorts/lXJPHUxwmtw) | [![Make it sound like a robot choking on a sandwich](docs/short-robot.jpg)](https://www.youtube.com/shorts/BrhgJpOalpI) | [![This synth is free. So what's the catch?](docs/short-catch.jpg)](https://www.youtube.com/shorts/30JDzWJym78) |
|---|---|---|
| A knob called Anger | A robot choking on a sandwich | So what's the catch? |

More on [YouTube](https://www.youtube.com/@smeltersynth).

## Install

1. Download the zip for your system from the [releases page](https://github.com/smeltersynth/smelter/releases/latest) and unpack it.
2. Copy the whole folder `Smelter.vst3` to your VST3 folder:

   | | |
   |---|---|
   | Windows | `C:\Program Files\Common Files\VST3` |
   | Mac | `/Library/Audio/Plug-Ins/VST3` |

3. Start your music program and let it look for plug-ins. In Ableton Live: Settings > Plug-Ins, switch on "Use VST3 Plug-In System Folders", then Rescan.

The files are not signed, so your system may warn you. On a Mac, allow it once with `xattr -dr com.apple.quarantine /Library/Audio/Plug-Ins/VST3/Smelter.vst3`.

Your own sounds are saved in `Documents/Smelter/Sounds`.

## Work with an AI assistant

![The agent page: write a wish, see every step, take any of them back](docs/agent.png)

Write a wish on the Agent page, like "darker, and the hit should be harder". With [Claude Code](https://claude.com/claude-code) on your computer, the button **Ask Claude** starts it with your own account and nothing but the tools of this one synth. It reads the sound, turns knobs while you listen, *measures* what that did, corrects itself, and tells you which knob to try next. Every step is in the journal and can be undone. A switch at the top of the page locks the sound for agents.

Any other assistant that speaks [MCP](https://modelcontextprotocol.io) can join as well. The program for it travels inside the plug-in:

```json
{
  "mcpServers": {
    "smelter": {
      "command": "C:\\Program Files\\Common Files\\VST3\\Smelter.vst3\\Contents\\Resources\\smelter-agent.exe"
    }
  }
}
```

It finds the open window by itself. Without one it works on a sound of its own and can save it for you. `smelter-agent tools` lists what it can do, `smelter-agent call listen` tries one tool from the command line.

An assistant cannot hear. `listen` plays the sound where nobody hears it and measures loudness, pitch, attack, length, brightness, frequency bands, dirt, width and clicks, and compares them with the time before. What sounds good is still for you to decide.

### Privacy and safety

- Without an agent, Smelter never goes online.
- Agents reach it only from your own computer, over a local connection with a random key that is stored in your user folder and changes for every window.
- What you write to an assistant, and the settings of the sound, go to the company behind that assistant.

## Join in

- **Send a sound.** Paste the file Smelter saved into [a form](https://github.com/smeltersynth/smelter/issues/new?template=sound.yml), and it can come with the next version, with your name on it. No code, no Git.
- **Tell us [where it runs](https://github.com/smeltersynth/smelter/issues/new?template=runs.yml)**, also if everything worked.
- **[Say what is wrong or missing](https://github.com/smeltersynth/smelter/issues/new/choose).**

[CONTRIBUTING.md](CONTRIBUTING.md) has the rest.

## How it is made

Most of the code is written by Claude, an AI assistant. [itsdpraven](https://github.com/itsdpraven) decides what Smelter becomes, plays it, and throws out what sounds bad. Because an assistant cannot hear, the sound is measured by tests: is every key in tune, do high notes fold back, does anything click, does every wave, warp and filter stay in a healthy range.

## Support Smelter

If you like Smelter and want to help with the costs of developing it, you can send a tip:

- **[Card, Apple Pay and more](https://buy.stripe.com/6oUeVffl1ebG8emd1G5os00)**, any amount, through Stripe
- **TRX** (TRON network): `TN73TS3EvrafqJg474KLq1jceJCtB6k2S5`

A tip is a thank you: it buys nothing and is not a donation to a charity. A star, a bug report or a sound you made helps as well.

## Licence

Use Smelter for any music, also music you sell. The program itself is not open source: please link to this page instead of passing on copies. The [licence](LICENSE.txt) is one short page. Versions 0.1.0 and 0.1.1 came out under the MIT licence, and that stays valid for them. The licences of the parts Smelter is built from are in the download as `LICENCES.txt`.

This is an independent project, not made or endorsed by Ableton, Anthropic or Steinberg. VST is a registered trademark of Steinberg Media Technologies GmbH.
