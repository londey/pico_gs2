# 0011: No sound in v1.0; HDMI audio later, streamed from the host

**Status:** Proposed (2026-12-05)

## Context

The GPU puts out video only (DVI, 720p, 75 MHz). A console needs sound, and
the question is where it comes from. A sound chip in the FPGA (voices
playing samples from SDRAM, as the PS1's SPU did) was considered, but the
FPGA is the graphics processor: at v1.1 it uses 78% of its logic cells and
68% of its block RAM (host-interface §17), and what room is left is
graphics'.

The host can make sound itself. The RP2350 drives an I2S DAC directly, its
PIO making the I2S signals and DMA feeding it from the game's mixer
(pico_racer2's sound plan); on Linux, the game plays through the PC.

## Decision

- **v1.0 is graphics only.** The GPU makes no sound and has no audio pins,
  registers or interface. Interface version 2 is unchanged.
- **Sound is the host's.** On the RP2350, an I2S DAC on its own pins
  (PCM5102A for line out, MAX98357A for a speaker), driven by PIO and DMA.
- **HDMI audio may come after v1.0,** by the host streaming the samples it
  already makes into the GPU, which sends them in HDMI data islands. Not
  planned yet; the notes below keep what it would need.

## Consequences

- No FPGA resources, timing or SDRAM bandwidth go to audio in v1.0.
- Sound comes out of the host's DAC, not the HDMI cable, until HDMI audio
  is built.
- If HDMI audio is built later:
  - **The link carries the samples.** Over SPI (about 1.9 MB/s,
    host-interface §11), with four 16-bit samples in a 64-bit write:
    22,050 Hz mono is about 5,500 transactions a second (about 90 a 60 fps
    frame, under 3% of SPI); 48 kHz stereo is 24,000 a second (400 a
    frame, about 11%). Over the 3 Mbaud serial link, 48 kHz stereo would
    take 73%, so HDMI audio is for the SPI link. How the samples arrive
    (a register written into a FIFO, or a ring in SDRAM the GPU reads) and
    how the host is paced (the FIFO's fill in `STATUS`, or credits) is
    for that plan, as an interface version 3.
  - **Clocking:** everything stays on `clk_core`. HDMI wants a standard
    rate; at 48 kHz against the 75 MHz pixel clock, audio clock
    regeneration's N = 6,144 and CTS = 75 MHz × 6,144 / (128 × 48 kHz) =
    75,000, a constant. The host's rate and the GPU's drift apart (two
    crystals), so the GPU's sample FIFO needs a few milliseconds of slack
    and the host paces itself by the GPU's demand, or the GPU resamples.
  - **The TMDS encoder** (`hw/video.snt`) gains TERC4 data islands, guard
    bands and the HDMI preamble, plus audio sample, audio clock
    regeneration and InfoFrame packets. At 720p a line's blanking is 370
    pixels and a packet about 44, with 45,455 lines a second for 48,000
    stereo samples: one packet a line keeps up.
    [hdl-util/hdmi](https://github.com/hdl-util/hdmi) is the reference,
    ported to Sinter rather than instantiated, so the twin still simulates
    everything.
