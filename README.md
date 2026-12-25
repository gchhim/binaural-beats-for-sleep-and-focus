# Binaural beats for sleep and focus

A single-page binaural beat player. Everything is in `index.html`: no build step and no dependencies beyond two Google Fonts.

Open `index.html` in a browser, put headphones on, and press Play.

## Tracks

| Track | Goal | Beat |
|---|---|---|
| Undertow | Deep sleep | 2 Hz (starts at 6 Hz and sinks over 10 minutes) |
| Low lamp | Winding down | 6 Hz |
| Clear morning | Calm alertness | 10 Hz |
| Index cards | Memory and study | 15 Hz |
| Long corridor | Focus | 20 Hz |

The music for each track is generated in the browser with the Web Audio API, then looped. The binaural tones, noise bed, music and overall volume each have their own slider, and a timer fades the sound out after 15 to 60 minutes.

## Notes

- The beat only exists on headphones, because each ear needs its own tone.
- Research on binaural beats is mixed. Treat this as pleasant background, not treatment.
- Keep the volume low. If you have epilepsy or a seizure disorder, ask your doctor first.
