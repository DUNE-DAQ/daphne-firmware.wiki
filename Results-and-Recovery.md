# Results and recovery

Keep evidence even when a test fails. A failure directory is often more useful
than a clean retry with the original clue erased.

## Minimum result record

Use one directory per board, mode, and run:

```text
evidence/
  DAPHNE-NNN/
    20260824T180000Z-selftrigger/
    20260824T190000Z-timing/
    20260824T200000Z-fullstream/
```

Each run should contain:

```text
identity.txt
firmware.txt
commands.log
configuration-readback.json
timing.log
waveforms-or-daq-files.txt
link-counters.txt
power.csv
result.txt
```

Do not edit raw logs after the run. Put explanations in `result.txt`.

## Simple result language

- `PASS` — every required check ran and met its acceptance rule.
- `FAIL` — a check ran and did not meet its rule.
- `BLOCKED` — a fixture, cable, license, DAQ release, or approved profile was
  unavailable.
- `NOT RUN` — outside this run's scope.

Do not turn `BLOCKED` or `NOT RUN` into `PASS`.

## Common recovery

**Checksum failed:** copy the complete release again. Never flash a mismatched
file.

**No JTAG target:** check board power, USB/JTAG cable, and `hw_server`.

**UART busy:** run `fuser -v "$SERIAL"` and close the owner cleanly. Do not
kill an active flash.

**No network address:** find the lease using the controlled MAC. Do not assume
U-Boot and Linux leases are the same.

**Port 40001 closed:** on serial, run:

```bash
systemctl status daphne --no-pager
journalctl -b -u daphne --no-pager | tail -100
```

**SSH host key changed after an authorized reflash:** check the new
fingerprint on serial first:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Use a per-board known-hosts file. Move only that small file aside after the
fingerprint is confirmed; never erase the workstation's complete
`known_hosts`.

**Timing failed:** save sampled endpoint states. Check cable/source, profile,
address, and lock bits before restarting `endpoint.service`.

**Configuration mismatch:** keep the readback JSON, configure log, and
post-configuration state. Check the first mismatch before writing again.

**Full-stream link is down:** stop, save all four link counters, and return to
the known recovery image if necessary. Diagnose one receiver/fiber path, but
repeat acceptance with all four links active.

**New image does not boot:** return to the complete known recovery kit as a
matched boot/firmware set. Do not replace only one boot file, device tree, or
FPGA image inside that set.
