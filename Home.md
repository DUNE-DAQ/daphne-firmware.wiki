# DAPHNE firmware test guide

This is the short operator path for testing one K26C DAPHNE board at a time.

It covers both firmware modes:

- **self-trigger**: configuration, waveform capture, RMS statistics, local
  timing, and self-trigger checks;
- **full-stream**: all four streaming links active together, timing behavior,
  and power comparison.

The same firmware image may be used on several boards. Every procedure names
one board so that a command cannot accidentally configure a second board.

## Start here

1. [Understand the architecture and register maps](Architecture-and-Register-Maps)
2. [Prepare one board](Prepare-One-Board)
3. [Run the read-only baseline](Read-Only-Baseline)
4. Choose a mode:
   - [Standalone and self-trigger test](Standalone-and-Self-Trigger-Test)
   - [Timing-interface test](Timing-Interface-Test)
   - [Full-stream test](Full-Stream-Test)
5. [Save results or recover](Results-and-Recovery)

Firmware developers should also read [Build and source checks](Build-and-Source-Checks).
Documentation changes follow the project [documentation style](Documentation-Style).

## Three command labels

- **READ ONLY** — health or register reads.
- **WRITES BOARD** — changes runtime configuration and requires the asset
  number as confirmation.
- **DESTRUCTIVE** — rewrites QSPI or eMMC. Use only for blank-board bring-up or
  explicit recovery.

Stop if the asset label, MAC address, target IP, firmware SHA, or mode is not
the one recorded for the board.

## What a pass means

A green source build is not board qualification. A board passes only when the
required runtime tests pass and the evidence records:

- board asset number and SOM identity;
- firmware mode, tag, and commit SHA;
- timing source and endpoint address;
- receiver/DAQ version for streaming tests;
- configuration readback;
- waveform or link-counter evidence;
- measured power for the requested operating points;
- operator, UTC time, and any failures or retries.

Read the release-candidate limitations before loading a board.
