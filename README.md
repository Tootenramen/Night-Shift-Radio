[![Night Shift Radio](docs/hero.png)](https://tootenramen.github.io/Night-Shift-Radio/)

# NIGHT SHIFT RADIO

**KRNL 3.AM: a fictional pirate radio station for everyone still on shift. Someone awake with you, at the hour nobody else is.**

**[Live demo](https://tootenramen.github.io/Night-Shift-Radio/)**

![preview](docs/preview.png)

## What you can do

- **Tune the dial.** Drag the needle (or use the arrow keys) between four frequencies: Rainy Desk, Server Hum, Neon Drive and Quiet Dawn. Each has its own synthesised sound, and the city outside the window changes colour with it.
- **Listen to Dot Matrix.** A warm, wry host reads endless generated-feeling segments: dispatches from night workers, pager poems, patch notes for the soul, shout-outs, a one-minute breathing break and a lullaby. 68 original segments, no repeats for hours.
- **Call in.** Type a line and Dot reads it back with a kind, pre-written reply picked by keyword. It never leaves your device.
- **Wind down.** Sleep timer fades the music over the final minute, then a goodnight. Or switch on Just music and Dot stays quiet.
- **Need a human right now?** Always one click away, and the call-in box opens it gently if someone writes something worrying.

| | |
|---|---|
| ![dispatch](docs/moment-1-dispatch.png) | ![tuning](docs/moment-2-tuning.png) |
| ![breathing](docs/moment-3-breathe.png) | ![dawn](docs/moment-4-dawn.png) |
| ![call in](docs/moment-5-callin.png) | ![mobile](docs/mobile.png) |

## How it works

- One self-contained `index.html`. No build step, no libraries, no network calls except one optional Google Fonts link. 100% client-side; nothing you type is stored or sent.
- The music is synthesised live in WebAudio: jazzy 7th and 9th chord progressions, FM electric-piano keys through tape saturation, a mellow bass, brushed drums, vinyl crackle, slow filter movement and ducking under the host's voice.
- Dot speaks with the browser's built-in speech synthesis. It auto-picks the best Natural/Online/Neural voice, chunks text by sentence, and works around the Chrome/Edge long-utterance bug. Captions always show what is being said.
- A shuffle-bag scheduler keeps the show fresh, with cooldowns for the long segments and a sign-off every time the real clock turns over the hour.
- The skyline, rain on the glass and window lights are drawn on a canvas. Reduced-motion is respected throughout.

Fictional station. A voice in the dark, not therapy.

**Skills this shows:** WebAudio generative sound design, canvas animation, speech synthesis, accessible UI (keyboard, focus, reduced motion, native dialogs), careful copy and safety design.

Built by Gustavo Freitas - [LinkedIn](https://www.linkedin.com/in/gustavo-freitas-69b93910b/) - [more projects](https://github.com/Tootenramen)
