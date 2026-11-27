# visualula

A phosphor-lab visualization of the Ferranti ULA — the ZX Spectrum's
custom chip that drives the raster, reads the keyboard matrix, generates
the beeper output and pulses the Z80 interrupt once per PAL frame.

Starting point for a "full ZX Spectrum" composed in iframes together
with [visualz80](https://visualz80.traeck.it). The other peripherals
(keyboard, cassette, memory map, upper ROM) can follow in their own
sibling sites.

Current status: **scaffold** — raster beam, port $FE bits, keyboard
scan and beeper waveform are driven by a synthetic timer, not a real
Z80. Wiring to visualz80 is the next step.

## Shows
- Ferranti ULA · 6C001E · 1982 · DIP‑40 with labeled pins (keyboard
  columns, data bus, address high, /INT, RGB, CSYNC, MIC/EAR/SPKR).
- Live port $FE breakdown (border RGB, MIC, BEEP bits) with an
  interactive border palette.
- Simulated PAL 50 Hz raster on a 256×192 canvas with retrace beam.
- 8×5 Spectrum keyboard matrix with scan-row highlight and synthetic
  key presses.
- Beeper scope driven by bit 4 of $FE.

## Run locally

```bash
open index.html
# or
docker build -t visualula . && docker run --rm -p 8080:80 visualula
```

## Deploy

Pushes to `main` build and deploy to the Hetzner swarm at
[visualula.traeck.it](https://visualula.traeck.it) via
`.github/workflows/deploy.yml` — identical pattern to the sibling repos.
