# Read-only baseline

Run this before either firmware mode. It does not configure the front end or
send triggers.

The examples assume:

```bash
KIT=/path/to/unpacked/recovery-kit
QA_ADDON=/path/to/unpacked/complete-qa-add-on
ASSET=DAPHNE-NNN
TARGET=192.0.2.10
QA="$QA_ADDON/qa"
FIRMWARE_MODE=self-trigger
```

## Check network and services — READ ONLY

```bash
ping -c 3 "$TARGET"
nc -zvw2 "$TARGET" 22
nc -zvw2 "$TARGET" 40001
```

If the kit contains a prepared board bundle:

```bash
"$KIT/bin/daphne-verify" --bundle "$BUNDLE" --target-ip "$TARGET"
"$KIT/bin/daphne-verify" --bundle "$BUNDLE" --ssh-target "root@$TARGET"
```

The SSH check verifies FPGA state, I2C buses, identity, and the `clockchip`,
`firmware`, `endpoint`, `hermes`, and `daphne` services.

From the serial console, the compact equivalent is:

```bash
cat /sys/class/fpga_manager/fpga0/state
systemctl is-active clockchip firmware endpoint hermes daphne
```

Good result: FPGA state `operating` and all five services `active`.

## Read all exposed slow-control values — READ ONLY

The complete QA add-on is separate from the smaller recovery kit and has an
offline wheelhouse. Point `QA` at its `qa` directory, then set it up once on
Cooper:

```bash
"$QA/bin/setup-python" --python /usr/bin/python3
"$QA/bin/daphne-qaqc" doctor --python /usr/bin/python3
QA_PYTHON=/usr/bin/python3
```

If you have only the smaller recovery kit, reset `QA` to its minimal client:

```bash
QA="$KIT/qa"
python3 -m venv "$QA/.venv"
"$QA/.venv/bin/python" -m pip install \
  -r "$QA/requirements-minimal.txt"
QA_PYTHON="$QA/.venv/bin/python"
```

Then read the board:

```bash
"$QA/bin/daphne-qaqc" readback \
  --asset "$ASSET" \
  --target "$TARGET" \
  --port 40001 \
  --channels 0-39 \
  --firmware-mode "$FIRMWARE_MODE" \
  --python "$QA_PYTHON"
```

Set `FIRMWARE_MODE` to the image that is actually loaded. Self-trigger mode
reads the threshold/counter bank. Full-stream mode skips that request because
the same addresses select stream inputs. The remaining readback covers
connectivity/test registers, monitors, all 40 channel trims and offsets, all
five AFE gain/bias settings, bias/current monitors, VBIAS control, and the
exposed AFE registers. It creates a UTC evidence directory and does not change
the board.

## Check Hermes without DUNE DAQ — READ ONLY

The complete QA add-on includes the standard-library client:

```bash
"$QA/bin/hermes-ipbus-smoke" --target "$TARGET" --json
```

Good result: exit code `0`, a 12-byte reply, and value `0xDEADBEEF`.

This is a real UDP/IPbus read through port 50001, the Hermes Linux bridge,
AXI, and the FPGA register. It does not compile or start DUNE DAQ, and it does
not prove the data path.

If the helper is absent from the smaller recovery kit, unpack the complete QA
add-on. Until then, record `NOT RUN — client not present`; do not replace this
check with an unreviewed write command.

## Stop conditions

Stop before configuration if any of these are true:

- reported identity does not match `ASSET`;
- target address maps to a different MAC address;
- FPGA state is not `operating`;
- a required service failed;
- readback times out or returns malformed data.
