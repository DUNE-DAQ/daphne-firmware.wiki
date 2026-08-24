# Prepare one board

Use an isolated test stand and handle only one board at a time.

## Set the test variables

Run this from the unpacked standalone/release kit on the Linux workstation:

```bash
KIT="$PWD"
ASSET=DAPHNE-NNN
TARGET=192.0.2.10
QA="$KIT/qa"
```

Replace `DAPHNE-NNN` and `192.0.2.10` with controlled inventory values. Do not
copy another board's IP address or MAC address.

## Check the files — READ ONLY

```bash
sha256sum -c KIT-SHA256SUMS
sha256sum -c qa/QA-MINIMAL-SHA256SUMS
```

Good result: every line ends in `OK`.

If a checksum fails, stop and copy the kit again. Do not flash or load a file
whose checksum failed.

## Prepare the workstation — READ ONLY

```bash
ip -brief address
ls -l /dev/serial/by-id/
find /opt/Xilinx -type f -name xsdb 2>/dev/null
systemctl is-active tftp.socket
```

Create the local station file once:

```bash
cp station/workstation.env.example station/workstation.env
nano station/workstation.env
export DAPHNE_STATION_FILE="$KIT/station/workstation.env"
```

Set the board-facing network interface, serial device, Xilinx `xsdb`, TFTP
root, and the absolute path to the kit's `python/` directory.

Run the non-writing preflight:

```bash
"$KIT/bin/daphne-preflight" \
  --station "$DAPHNE_STATION_FILE" \
  --offline
```

Good result: `PREFLIGHT PASSED`.

## Open the serial console — READ ONLY

```bash
SERIAL=/dev/serial/by-id/usb-YOUR_DAPHNE_SERIAL_DEVICE
screen "$SERIAL" 115200
```

Press Enter if the login prompt is hidden. Use the account installed during
provisioning. Leave `screen` with `Ctrl-A`, then `K`, then `y`.

If the serial device is busy:

```bash
fuser -v "$SERIAL"
```

Close an old terminal cleanly. Never kill a live flash or provisioning
process.

## Continue with a booted board

Do not reflash it. Go directly to the [read-only baseline](Read-Only-Baseline).

## Optional: Prepare a blank board — DESTRUCTIVE

Only use this for a blank board or an explicitly authorized recovery. QSPI and
eMMC writes can erase the target.

First load U-Boot into RAM:

```bash
"$KIT/bin/daphne-preflight" --station "$DAPHNE_STATION_FILE"
"$KIT/bin/daphne-bootstrap-uboot" --asset "$ASSET"
```

Good result: a captured `ZynqMP>` prompt. This first step does not write flash.

Follow `START-HERE.md` in the kit to capture the SOM EEPROM, allocate the
controlled board record, and prepare a per-board bundle. Then run these one at
a time:

```bash
"$KIT/bin/daphne-flash-qspi" --bundle "$BUNDLE"
"$KIT/bin/daphne-flash-emmc" --bundle "$BUNDLE"
"$KIT/bin/daphne-boot-provision" --bundle "$BUNDLE"
```

Stop on the first nonzero exit code. If power fails during the eMMC write,
restart the complete eMMC flash stage; do not continue from a partial image.
