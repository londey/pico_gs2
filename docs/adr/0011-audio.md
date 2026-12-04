# 0011: Audio: an I2S DAC and a sound chip in the FPGA

**Status:** Proposed (2026-12-04)

## Context

The GPU puts out video only (DVI, 720p, 75 MHz). A console needs sound.
The game runs on Linux over the 3 Mbaud serial link first and on an RP2350
over SPI later, and the serial link carries about 33,000 transactions a
second, nearly all of them needed for drawing. HDMI audio is wanted
eventually, but means turning the DVI output into HDMI with data islands.

## Decision

docs/design/audio.md has the plan:

- **Output first through an I2S DAC** (PCM5102A, or MAX98357A for a
  speaker) on the GPIO header's Raspberry Pi I2S pins (GPIO 18, 19 and 21),
  so Pi DAC boards fit.
- **The sound is made in the FPGA:** a sound chip whose voices play
  samples the host has uploaded into SDRAM, as the PS1's SPU did. Not on
  the RP2350, which would leave the Linux host silent, and not streamed
  from the host, which would take 73% of the serial link.
- **Everything on `clk_core`:** 48 kHz exactly, its bit clock from a phase
  accumulator; no new clock domain.
- **One sample stream** (a stereo Q1.15 frame per 48 kHz strobe), which the
  I2S output reads and an HDMI packetiser will read later.
- **First step, Phase 27:** the clock, the stream, the I2S output and a
  power-on test chime, with no change to the host interface.

## Consequences

- Sound works the same with either host, for a few transactions a sound.
- The voices are interface version 3: new registers, none of version 2's
  changed.
- The FPGA, at 78% of its cells, has to find room for the voices; their
  count is the knob.
- HDMI audio later is a consumer of the same stream, and needs N = 6,144,
  CTS = 75,000 at 48 kHz against the 75 MHz pixel clock.
- If the DAC dislikes the fractional bit clock, integer clocks at
  48.828 kHz are a rebuild away, at the cost of a non-standard rate for HDMI.
