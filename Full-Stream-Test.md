# Full-stream test

This is the acceptance sequence for the full-stream release candidate. Test
one DAPHNE board at a time, with all four links from that board active
together.

**Current gate: `BLOCKED` — the exact Cooper implementation/package check has
not run and there is no verified full-stream firmware ZIP yet.** Run the
read-only baseline if useful, but do not load the source candidate. Continue
this page only after the release directory contains `SHA256SUMS`, a firmware
ZIP, and both release checkers pass.

## Before loading the image

Record:

- board asset and SOM identity;
- full-stream firmware tag and commit SHA;
- overlay checksum;
- receiver host and four link/port assignments;
- DUNE DAQ 5.x release/build identifier;
- timing-master profile;
- power-instrument asset and units.

Run the [read-only baseline](Read-Only-Baseline) with the known recovery image
first. Save that evidence before changing firmware.

## Check the release — READ ONLY

From the unpacked full-stream release directory:

```bash
./check-release.sh
```

Then use the exact ZIP and directory printed in the release notes:

```bash
BUILD_SHA=REPLACE_WITH_RELEASE_SHA7
unzip "daphne-fullstream-firmware-$BUILD_SHA.zip"
cd "firmware-$BUILD_SHA"
./check-build-results.sh
```

Good result: both commands end in `RESULT: PASS`. Read every printed
release-candidate limitation before continuing.

## Load the full-stream overlay — WRITES BOARD

Use the deployment tool and exact overlay named in the release notes. Record
the command and its log. Do not mix `.bin`, `.dtbo`, `.bit`, or `.xsa` files
from different commits.

After loading, repeat on the board:

```bash
cat /sys/class/fpga_manager/fpga0/state
systemctl is-active clockchip firmware endpoint hermes daphne
```

Good result: FPGA `operating` and required services `active`.

## Configure all 40 channels — WRITES BOARD

The complete QA add-on contains the CERN VST full-stream reference. It must be
reviewed and approved for this stand; its presence is not automatic approval.
It explicitly lists channels `0-39` in `full_stream_channels`.

Render first:

```bash
PROFILE="$QA/source/cern-vst/pds-configs-vst/np02_daphne_fullstream.json"

"$QA/bin/daphne-qaqc" configure \
  --asset "$ASSET" \
  --target "$TARGET" \
  --profile "$PROFILE" \
  --confirm-write "$ASSET" \
  --python "$QA_PYTHON" \
  --dry-run
```

Review every field, then remove `--dry-run`. Good result: summary status
`"passed"`, readback `pass: true`, and no mismatches.

## Start the four-link receiver

Use the command supplied with the prepared DUNE DAQ 5.x test release. The
exact receiver command is intentionally not hard-coded until that release and
its configuration are frozen.

The DAQ configuration must map all four links from this one board and record:

- run number and DAQ release;
- link-up state for each link;
- packets and bytes per link;
- CRC, framing, drop, overflow, and sequence-error counters;
- start/stop times and output file names.

If there is no reviewed DAQ 5.x command/configuration, mark this stage
`BLOCKED — receiver release not prepared`. Do not substitute an unknown
production configuration.

## Stream and observe

With all four links active together:

1. Record counters at start.
2. Stream for the agreed soak interval.
3. Record counters during the run and at stop.
4. Confirm every link continues to advance.
5. Confirm error/drop/overflow counters stay at accepted values.
6. Verify output files can be opened and contain expected channels.

## Check timing while streaming

Complete the [timing-interface test](Timing-Interface-Test) before the run.
During streaming, send the agreed timing commands and correlate command IDs
and timestamps with DAQ data and link counters.

Any loss of endpoint readiness, invalid timestamp, stopped link, or unexplained
counter jump fails this stage.

## Measure power

Use the same supply, voltage, cables, and meter for every point. Record volts,
amps, watts, UTC time, and operating state:

1. powered, FPGA not loaded;
2. full-stream image loaded, links idle;
3. one link active, if useful for diagnosis;
4. all four links active together;
5. all four links plus timing commands during the soak.

Vivado vectorless power is only an estimate. Board acceptance uses measured
values.

## Pass boundary

The candidate passes only when configuration readback, all four links, timing
behavior, data integrity, and measured power are all recorded. A generated
bitstream or four instantiated transceivers alone is not a board pass.
