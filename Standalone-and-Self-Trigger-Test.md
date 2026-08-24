# Standalone and self-trigger test

Standalone means the board uses its local clock. It does not claim timing
endpoint synchronization. Run the [read-only baseline](Read-Only-Baseline)
first.

## 1. Check local timing — READ ONLY

```bash
ssh "root@$TARGET" 'sh -s -- standalone' \
  < "$QA/bin/daphne-timing-check"
```

Good result:

- clock source is `0` (local);
- both lock bits are `1` (`0x00000003`);
- final line says `RESULT: PASS`;
- checker explicitly says endpoint synchronization is not claimed.

## 2. Render the configuration — READ ONLY

```bash
PROFILE="$QA/profiles/cern-vst-selftrigger-reference.json"

"$QA/bin/daphne-qaqc" configure \
  --asset "$ASSET" \
  --target "$TARGET" \
  --port 40001 \
  --profile "$PROFILE" \
  --confirm-write "$ASSET" \
  --python "$QA/.venv/bin/python" \
  --dry-run
```

Review the rendered JSON. Confirm the target IP, DAQ slot, all 40 channels,
five AFEs, bias setting, self-trigger threshold, and that
`full_stream_channels` is empty.

## 3. Configure and read back — WRITES BOARD

Remove `--dry-run` only after the profile is approved for this board:

```bash
"$QA/bin/daphne-qaqc" configure \
  --asset "$ASSET" \
  --target "$TARGET" \
  --port 40001 \
  --profile "$PROFILE" \
  --confirm-write "$ASSET" \
  --python "$QA/.venv/bin/python"
```

Check the newest result:

```bash
RUN=$(find "$QA/evidence/$ASSET" -mindepth 1 -maxdepth 1 \
  -type d -name '*-configure' | sort | tail -1)

python3 -m json.tool "$RUN/qa-summary.json"
python3 -m json.tool "$RUN/configuration-readback.json"
```

Good result: summary `PASS`, readback `pass: true`, and an empty `mismatches`
list.

## 4. Capture waveforms and RMS — SENDS SOFTWARE TRIGGERS

Do this only when the board is not in a DAQ run:

```bash
"$QA/bin/daphne-qaqc" capture \
  --asset "$ASSET" \
  --target "$TARGET" \
  --port 40001 \
  --capture-channels 0-39 \
  --waveforms 20 \
  --samples 2048 \
  --trigger software \
  --confirm-trigger "$ASSET" \
  --python "$QA/.venv/bin/python"
```

The command prints per-channel mean, standard deviation, mean-removed AC RMS,
total RMS, and peak-to-peak. It saves raw `uint16` waveforms plus CSV, JSON,
PNG, and HTML summaries.

Check the newest capture:

```bash
RUN=$(find "$QA/evidence/$ASSET" -mindepth 1 -maxdepth 1 \
  -type d -name '*-capture' | sort | tail -1)

python3 -m json.tool "$RUN/qa-summary.json"
ls -lh "$RUN/waveforms/"
od -An -tu2 -N128 "$RUN/waveforms/channel_0.dat"
```

The PNG files are statistical/FFT summaries. The `.dat` files contain the
actual waveform samples.

## 5. Self-trigger with timing commands

First complete the [timing-interface test](Timing-Interface-Test). Then repeat
the capture using the fixture's approved external trigger/timing sequence:

```bash
"$QA/bin/daphne-qaqc" capture \
  --asset "$ASSET" \
  --target "$TARGET" \
  --capture-channels 0-39 \
  --waveforms 20 \
  --samples 2048 \
  --trigger external \
  --confirm-trigger "$ASSET" \
  --python "$QA/.venv/bin/python"
```

This can wait until a real timing command arrives. A timeout is a failure of
the test setup or trigger path; it is not evidence of a quiet detector.
