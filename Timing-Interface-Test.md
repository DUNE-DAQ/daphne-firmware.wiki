# Timing-interface test

This checks the endpoint that `endpoint.service` configures and reads. Test one
board first in local-clock mode and then with the real timing source connected.

## 1. Save the standalone baseline — READ ONLY

```bash
EVIDENCE="$QA/evidence/$ASSET"
mkdir -p "$EVIDENCE"
KH="$EVIDENCE/ssh-known-hosts"
OUT="$EVIDENCE/$(date -u +%Y%m%dT%H%M%SZ)-timing-standalone.log"

ssh -o UserKnownHostsFile="$KH" \
  -o StrictHostKeyChecking=accept-new \
  "root@$TARGET" 'sh -s -- standalone' \
  < "$QA/bin/daphne-timing-check" > "$OUT" 2>&1
RC=$?
cat "$OUT"
echo "exit code: $RC"
```

Good result: local source, both locks set, and exit code `0`. This does not
require endpoint state `ST_READY`.

## 2. Connect the real timing source

Do not switch sources during a DAQ run. Connect and enable the approved timing
master. The installed board bundle must contain:

```text
TIMING_PROFILE=endpoint-sync-v14
ENDPOINT_CLOCK_SOURCE=1
ENDPOINT_ADDR_HEX=<the assigned endpoint address>
```

Install those values through the deployment/profile tool. Do not hand-edit
the board identity file just to make the test pass.

## 3. Apply the endpoint profile — WRITES TIMING CONTROL

Starting `endpoint.service` selects the endpoint clock and pulses the required
resets. Run this only when it is safe:

```bash
ssh -o UserKnownHostsFile="$KH" "root@$TARGET" \
  'grep -E "^(TIMING_PROFILE|ENDPOINT_CLOCK_SOURCE|ENDPOINT_ADDR_HEX)=" /etc/daphne-board.env && systemctl restart endpoint.service'
```

If the printed values are wrong, stop before the restart.

## 4. Sample endpoint behavior — READ ONLY

```bash
OUT="$EVIDENCE/$(date -u +%Y%m%dT%H%M%SZ)-timing-connected.log"

ssh -o UserKnownHostsFile="$KH" "root@$TARGET" \
  'sh -s -- timing --samples 20 --interval-ms 200' \
  < "$QA/bin/daphne-timing-check" > "$OUT" 2>&1
RC=$?
cat "$OUT"
echo "exit code: $RC"
```

Every sample must show:

- source `1`;
- both clock locks set;
- assigned endpoint address;
- state `0x8 (ST_READY)`;
- `timestamp_ok=1`.

The normal complete endpoint-status word is `0x00000018`: ready state `0x8`
plus timestamp-valid bit `0x10`.

## 5. Exercise timing commands

Use the timing-master sequence approved for the stand. For each command,
record:

- command type and UTC time;
- endpoint state before and after;
- timestamp before and after;
- trigger/event count seen by the board;
- matching receiver or waveform evidence.

The endpoint checker is intentionally read-only. It does not generate timing
commands. Do not report this step as passed until the timing-master command log
is saved.

## Failure clues

- `locks=0/1` or `1/0`: check source and cable first.
- state `0x1` through `0x7`: endpoint is waiting; check source/profile.
- state `0xC` through `0xF`: save the log before restarting.
- state `0x8` with `timestamp_ok=0`: timestamps are invalid.
- values change between samples: keep every sample; do not hide an intermittent
  failure behind a final good read.
