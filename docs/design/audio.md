# Audio: plan

The plan for sound: an I2S DAC on the GPIO header first, then a sound chip
in the FPGA that plays samples from SDRAM, then HDMI audio from the same
samples. ADR [0011](../adr/0011-audio.md) records the decision.

**Status:** proposed. Nothing here is built. Phase 27 (§7) is the first
step: a test tone out of the DAC, with no change to the host interface.

## 1. Goal

- **Sound out of the board,** on a 3.5 mm jack or a speaker, from an I2S
  DAC on the GPIO header. The same DAC suits a portable later.
- **The same with any host:** a game on Linux over the serial link, and on
  the RP2350 over SPI, sound the same, for the same transactions.
- **One sample stream** inside the FPGA, which the I2S output reads now and
  an HDMI audio packetiser can read later, with no change to whatever
  makes the samples.
- **Cheap on the link:** sound effects and music cost a few transactions a
  frame, not a stream of samples.

## 2. Where the sound is made

Three places could make the samples:

| | Where | Link cost | HDMI later | Cost to the FPGA |
|---|---|---|---|---|
| A | **A sound chip in the FPGA**: voices that play samples from SDRAM, mixed in hardware | a few transactions a sound | the samples are already in the FPGA | voices, a mixer, SDRAM reads |
| B | The RP2350 mixes and drives its own I2S DAC (PIO) | none | the samples must still reach the FPGA | none |
| C | The host mixes and streams PCM into the FPGA | 24,000 transactions a second at 48 kHz stereo | the samples are in the FPGA | a FIFO |

**C** doesn't fit the serial link: 48 kHz stereo 16-bit is 192 KB/s, and
`MEM_DATA` carries two stereo samples in each 9-byte write, so 24,000
transactions a second, 73% of the link's 33,000 (host-interface §10),
before drawing anything. Over SPI it is about 11%, which is affordable but
not free.

**B** costs the FPGA nothing, but only works on the RP2350: the game runs
on Linux first, where the board would be silent. HDMI audio would need the
samples in the FPGA anyway, which is C again.

**A is the plan.** It is the PS1's answer (its SPU played 24 voices of
ADPCM from its own sound RAM, the CPU only keying them on and off) and suits
a PS1/N64-era GPU. A key-on is a handful of transactions, an engine's pitch
one a frame, on either link. The samples are uploaded once, through
`MEM_ADDR`/`MEM_DATA` as textures are, into the host's 30 MB of SDRAM
(host-interface §9.2).

A keeps C's one advantage for the RP2350: a voice that loops over a ring
buffer in SDRAM, which the host keeps filling ahead of the voice's play
position, is a PCM stream (§5.3). Software mixing or a music player on the
RP2350 needs no other hardware.

## 3. Clocking

Everything audio runs on `clk_core`, 75 MHz: the sample stream, the I2S
output, and later the HDMI packetiser, which has to be on the pixel clock
anyway. No new clock domain, no crossing (Sinter's `async_fifo` is slow,
CLAUDE.md), and the twin simulates it cycle for cycle.

**48 kHz, exactly, against `clk_core`.** I2S at 64 bit clocks a frame
(16-bit samples in 32-bit slots) needs BCLK = 3.072 MHz, which 75 MHz
doesn't divide: 75 / 3.072 = 24.414. An `AudioClock` block makes BCLK with
a phase accumulator: add 256 each cycle, modulo 3,125, and toggle BCLK at
each wrap. That toggles at 75 MHz × 256 / 3,125 = 6.144 MHz, so BCLK is
3.072 MHz on average and LRCLK, BCLK / 64, is 48,000 Hz exactly. Each BCLK
half-period is 12 or 13 core cycles, so an edge is up to 13.3 ns (one core
cycle) from where it would ideally be: about 4% of a BCLK period. The
sample strobe, once per LRCLK period, is 1,562 or 1,563 cycles apart.

**The fallback is jitter-free at 48.828 kHz.** With an increment of 1 and
a modulus of 12, BCLK is 75 / 24 = 3.125 MHz and fs is 48,828.125 Hz, 1.7%
fast. Both are constants of the same block (overridable with `-D`), so if
the DAC dislikes the fractional BCLK (it derives its own system clock from
BCLK with a PLL, §4), the fallback is a rebuild. Phase 27 measures which.

Exact 48 kHz is the better start because HDMI needs a standard rate (§6).

A third choice, the PLL's spare `CLKOS3` output (750 MHz / 61 = 12.295 MHz,
256 × 48.03 kHz) as an audio master clock, isn't needed: neither DAC below
needs a master clock, and it would add a clock domain and a crossing.

## 4. Pins and DACs

**Pins:** the ICEpi Zero's GPIO header is the Raspberry Pi Zero's, and its
pin file names each pin by the Pi's GPIO number
(`external/icepi-zero/gateware/v1.3/icepi-zero-v1_3.lpf`). Use the Pi's
I2S pins, so Raspberry Pi I2S DAC boards plug straight in:

| Signal | Pi GPIO | Header pin | Ball | Direction |
|---|---|---|---|---|
| BCLK | 18 | 12 | N4 | out |
| LRCLK (WS) | 19 | 35 | E4 | out |
| DIN (to the DAC) | 21 | 40 | F2 | out |
| (Pi's I2S in, unused) | 20 | 38 | F1 | — |

These don't overlap the Pi's SPI0 pins (GPIO 8 to 11, and 25, which the
board's pin file calls `pi_ce0`, `pi_miso`, `pi_mosi`, `pi_sclk` and
`pi_nirq`), the natural place for the SPI link (host-interface §11). All
three are outputs from registers on `clk_core`, LVCMOS33, `DRIVE=4`.

**Format:** standard (Philips) I2S: LRCLK low for left; each sample's MSB on
the second BCLK after LRCLK changes; DIN changes on BCLK's falling edge and
the DAC samples it on the rising edge. 16-bit signed samples (Q1.15) at the
top of 32-bit slots, the 16 bits below them zero.

**DACs.** Both of these need no master clock and accept 64 BCLKs a frame:

- **PCM5102A** (TI), the first choice: a stereo line-out DAC, 112 dB SNR,
  on cheap breakout boards with a 3.5 mm jack, and on Pi pHAT boards. With
  its `SCK` pin tied to ground it makes its own clock from BCLK with a PLL
  ("3-wire" mode). Its control pins must be strapped: `FMT` low (I2S),
  `XSMT` high (not muted), `FLT` low, `DEMP` low. The common purple
  breakout leaves some of these to solder bridges on its back; check them
  before blaming the gateware. Line level: into powered speakers or an
  amplifier, not straight into headphones.
- **MAX98357A** (Analog Devices), for the portable: a mono class-D
  amplifier, about 3 W into a 4 Ω speaker, straight from I2S. Its
  `SD_MODE` pin picks left, right or (left + right) / 2, and its `GAIN`
  pin the gain. Two make stereo; Pi "speaker bonnets" carry two on the same
  three pins.

Everything above reads either; the choice is the board's, not the
gateware's.

## 5. The design

```text
                      clk_core, 75 MHz
  ┌──────────────┐  strobe (48 kHz)
  │  AudioClock  │──────────────┬─────────────────────┬──────────────┐
  └──────────────┘  bclk edges  │                     │              │
                                ▼                     ▼              ▼
  ┌──────────────┐   ┌─────────────────┐   ┌────────────────┐  ┌──────────────────┐
  │ voices (§5.2)│──▶│ mixer → master  │──▶│ sample stream  │─▶│ I2S out (§5.4)   │─▶ pins
  │ SDRAM reads  │   │ volume, clip    │   │ left, right    │  └──────────────────┘
  └──────────────┘   └─────────────────┘   │ Q1.15, held a  │  ┌──────────────────┐
  ┌──────────────┐          ▲              │ whole frame    │─▶│ HDMI packetiser  │─▶ TMDS
  │ test tone    │──────────┘              └────────────────┘  │ (later, §6)      │
  └──────────────┘                                             └──────────────────┘
```

### 5.1 The sample stream

The one interface between whatever makes sound and whatever sends it out:

- **`strobe`:** one `clk_core` cycle, once per sample period (48 kHz),
  from `AudioClock`.
- **`left`, `right`:** `i16` (Q1.15), a register pair the mixer loads at
  `strobe`, held until the next one.
- **No back-pressure.** Consumers take a frame at `strobe` or miss it; a
  producer that isn't ready repeats the last frame (and a sticky flag says
  so, for the tests).

Producers have the whole sample period, 1,562 cycles, to make the next
frame, so the mixer can be one multiply-accumulate shared by every voice in
turn. Consumers latch at `strobe`: the I2S output into its shift register
at the start of the next LRCLK period, the HDMI packetiser into a small
FIFO it drains in the blanking (§6).

The stream is a `#[module]` output in `hw/audio.snt`; `Gpu` routes it.

### 5.2 Voices (after Phase 27)

The sound chip, sketched here so the stream fits it; its own document and
interface version come when it is built.

- **16 voices** (24 if they fit), each: a start address and a loop address
  in SDRAM; a pitch, UQ4.12 (1.0 plays at 48 kHz), so samples recorded at
  any rate play at the right speed; left and right volume, Q1.15; an
  envelope (attack, decay, sustain, release, as the SPU's); key on and key
  off. Formats: 16-bit PCM first, 4-bit ADPCM (four times the sound per
  byte) later.
- **Interpolation:** linear between two samples; the SPU's four-tap
  Gaussian if it fits.
- **SDRAM:** each voice has a small buffer (16 to 32 words, all in one
  DP16KD) refilled by a run when half empty. 16 voices of 16-bit PCM read
  768,000 words a second, in 32-word runs about 1.3% of the SDRAM's cycles
  with each run's overhead; the arbiter serves them below scan-out, which
  the buffers' depth allows. ADPCM reads a quarter of that.
- **Registers:** additive, in free addresses (0x50 to 0x5F, say): a voice
  select, the voice's fields, a key-on and a key-off mask, master volume, a
  status with each voice's play position. They don't drain the drawing
  pipeline (like `SCRATCH`, host-interface §8), so a key-on is heard when
  the parser reaches it, at most one FIFO's worth of transactions (15 ms on
  the serial link) after the host sent it. This is interface version 3: no
  version 2 register changes.
- **Estimated cost** (±50%, as the setup engine brief's): 1,000 to 2,000
  logic cells, 1 or 2 DP16KD, 1 or 2 multipliers. The GPU uses 78%, 68% and
  43% today (host-interface §17), so it fits, but timing at 75 MHz has to
  be won as each v1.1 phase did.

### 5.3 Streaming

A voice that loops over a ring buffer in SDRAM plays whatever the host
writes there. The host reads the voice's play position from the status and
keeps the ring filled ahead of it with `MEM_DATA`. That is how the RP2350
would stream software-mixed sound or music: about 11% of the SPI link at
48 kHz stereo, less at lower rates (a voice's pitch plays a 24 kHz ring at
48 kHz). Over the serial link it is too expensive for anything but short
or low-rate sound (§2).

`MEM_DATA` writes empty the texture cache and wait for drawing
(host-interface §9). A ring refill is several writes in a row, once or
twice a frame, so that costs little, but a write that doesn't wait (a
second data register for audio memory) is worth considering when the
voices are built.

### 5.4 The I2S output

A 32-bit shift register per channel, loaded from the stream at the frame's
start, shifted out MSB first on BCLK's falling edges, with LRCLK changing a
BCLK before each slot's MSB (§4). `bclk`, `lrclk` and `din` are registers,
`out_i2s_*` ports of `Gpu`, which `board/top.sv` sends to the pins. About
100 cells.

## 6. HDMI audio (later)

The display is DVI today: video periods and control periods only.
HDMI audio adds data islands in the blanking, which carry:

- **Audio sample packets:** up to four stereo frames each. At 720p there
  are 45,455 lines a second and 48,000 frames, so one packet a line, with
  one or two frames in it, keeps up; the packetiser's FIFO of the stream's
  frames needs only a few entries. Each line's blanking is 370 pixels; a
  packet with its preamble and guard bands takes about 44.
- **Audio clock regeneration packets:** N and CTS, from which the sink
  makes its audio clock, 128 fs = f_TMDS × N / CTS. With fs exactly 48 kHz
  against `clk_core`: N = 6,144 and CTS = 75 MHz × 6,144 / (128 × 48 kHz)
  = 75,000, a constant, since both come from one PLL. (With the 48.828 kHz
  fallback, CTS = 73,728, declaring a rate 1.7% off any standard one, which
  a sink may refuse; hence exact 48 kHz, §3.)
- **InfoFrames:** an Audio InfoFrame and an AVI InfoFrame, once a frame,
  and channel status bits saying 48 kHz in the sample packets.

The TMDS encoder (`hw/video.snt`) gains TERC4 coding for data islands,
guard bands and the HDMI video preamble. [hdl-util/hdmi](https://github.com/hdl-util/hdmi)
(SystemVerilog) is the reference for the packets and their timing; it
would be ported to Sinter, not instantiated, so the twin keeps simulating
everything.

None of this changes the stream: the packetiser is one more consumer of
§5.1, and the I2S output keeps working beside it.

## 7. Phases

| Phase | Work | Gate |
|---|---|---|
| 27 | `hw/audio.snt`: `AudioClock`, the sample stream, the I2S output, and a test tone as the only producer; the pins in `board/top.sv` and the LPF. No register changes. | Twin: an I2S receiver model decodes the tone exactly. On the board: the tone from a PCM5102A, and whether exact 48 kHz or the fallback is kept (§3) |
| 28 | This plan's voices as a design note, and interface version 3's audio registers | Approved |
| 29 | Voices, 16-bit PCM, the mixer; streaming (§5.3); `gs-proto` and `gs-host` gain the registers and a sound to play | Twin tests against a reference mixer, sample-exact; on the board, sounds keyed from `gs-host` |
| 30 | ADPCM, envelopes, interpolation; resources and timing | Sample-exact; at 75 MHz or better |
| later | HDMI audio (§6) | The same tone and sounds from a TV's speakers |

### 7.1 Phase 27 in detail

**The tone:** a power-on chime, so every power-up checks the path and
nothing needs a register: half a second of 440 Hz on the left only, then
half a second of 880 Hz on the right only, then silence. A wrong channel
order or a swapped LRCLK shows itself at once. A constant (`-D
AUDIO_TONE=1`) makes the tone continuous, for a scope or a spectrum
analyser. The tone is a triangle wave from a phase accumulator at −12 dBFS:
no ROM, no multiplier, and its samples are easy to compute in a test.

**Files:**

- `hw/audio.snt`: `AudioClock` (the phase accumulator, its increment and
  modulus as constants), `I2sOut`, `TestTone`, and an `Audio` `#[module]`
  wrapping them, whose `Out` is the stream and the three pins.
- `hw/gpu.snt`: steps `Audio` once a cycle, outputs `out_i2s_bclk`,
  `out_i2s_lrclk`, `out_i2s_din`.
- `board/top.sv` and `board/icepi_zero.lpf`: three outputs, `i2s_bclk`
  (N4), `i2s_lrclk` (E4), `i2s_din` (F2).
- `models/i2s/`: a pin-level I2S receiver, as `models/sdram/` is for the
  SDRAM: it decodes frames from the three pins and checks the format, 64
  BCLKs a frame, the MSB a BCLK after LRCLK, DIN stable around each rising
  edge, and the frame rate (48,000 Hz averaged over a second of samples).
- `sim/tb`: a test that runs the chime and compares every decoded sample
  with the triangle computed in Rust; `hw/tests/audio_tb.*.csv` stimulus for
  `AudioClock` alone, so `just check` runs it with `--cosim`.

**On the board:** a PCM5102A breakout on header pins 12, 35 and 40 (plus
3.3 V and ground), into powered speakers. Listen for the chime; then, with
the continuous tone, look at BCLK on a scope and at the tone's spectrum
(a PC's line in is enough) for noise from the fractional BCLK. If there is
any, rebuild with the fallback constants and compare.

**Cost:** a few hundred cells, no DP16KD, no multiplier. `just perf
--check` must still pass: Phase 27 doesn't touch the SDRAM.

## 8. Verification

As for drawing: the generated simulator is the reference. Each phase's
samples are checked sample-exact against a Rust model (the tone, then a
reference mixer in `models/`), the I2S receiver model checks the pins'
timing as the SDRAM model checks the datasheet's, and every stimulus file
runs with `--cosim` against Verilator.

## 9. Risks

- **The DAC and the fractional BCLK.** Both DACs make their clocks from
  BCLK with a PLL. If 13 ns of edge jitter costs audible quality, the
  fallback is integer clocks at 48.828 kHz (§3), at the price of HDMI
  audio's standard rate; or a clean master clock from `CLKOS3` and a clock
  crossing.
- **Room in the FPGA.** 78% of the logic cells are used. The voices are
  the big part; their count is the knob. The tone and I2S are small.
- **Timing.** The voices add an SDRAM requester; the arbiter has been the
  critical path before (host-interface §17). Registering the request, as
  scan-out's is, comes first.
- **The header is shared.** The RP2350 will sit on the same header (SPI0
  pins). A Pi DAC board on top and the RP2350's wires underneath need a
  physical plan; the pins themselves don't clash.
- **HDMI sinks and 75 MHz.** The display already runs 1% fast (75 MHz, not
  74.25) and sinks accept it. With ACR the audio follows the TMDS clock, so
  the sink's audio is 48 kHz by its own reckoning; one TV should be tried
  early when HDMI audio starts.
