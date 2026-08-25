# Architecture and register maps

These diagrams are maintained with the firmware source and copied here so an
operator can connect each test to the hardware path it exercises.

## Subsystem hierarchy

![DAPHNE firmware subsystem hierarchy](images/architecture/subsystem_hierarchy.svg)

Solid boxes are repo-owned boundaries. Dashed boxes are imported or
compatibility-lane blocks. This is a structural view, not the runtime order.

## Runtime acquisition path

![DAPHNE runtime acquisition path](images/architecture/runtime_dataflow.svg)

The main self-trigger path is AFE input, frontend boundary, trigger/filter,
peak descriptors, STC3 record builder, two-lane mux, then Hermes transport.
The spy buffer is an observation path used by the waveform/RMS test.

## Clock and timing topology

![DAPHNE clock and timing topology](images/architecture/clock_topology.svg)

The timing test checks the local/endpoint clock selection, MMCM locks,
endpoint state, address, and timestamp-valid bit at the trust boundary shown
here.

## Readiness contracts

![DAPHNE readiness contracts](images/architecture/readiness_contracts.svg)

Configuration, timing, and alignment must be ready before trigger or capture
results are meaningful.

## Build flow

![DAPHNE firmware build flow](images/architecture/build_flow.svg)

The build products are `.bit`, `.bin`, `.xsa`, `.dtbo`, the Linux overlay ZIP,
and implementation reports. Those files must come from one commit and stay
together.

## Descriptor identity

![DAPHNE descriptor identity](images/architecture/descriptor_identity.svg)

A self-trigger descriptor is identified by geometry/channel plus frame time
and sample start. This matters when checking for duplicate or missing records.

## Dead-time bottleneck

![DAPHNE dead-time bottleneck cascade](images/architecture/deadtime_bottleneck_cascade.svg)

The current first-order self-trigger bottleneck is the per-channel STC3 record
builder, followed by its FIFO and the shared two-lane mux. Transport cleanup
alone does not remove builder-driven dead time.

## PS-visible register windows

The two firmware modes do **not** have one interchangeable register map. In
particular, `0xA0010000` means thresholds/counters in self-trigger firmware and
stream-input selection in full-stream firmware. Confirm the loaded mode and
commit before any write.

Detailed source maps:

- [self-trigger map](https://github.com/DUNE-DAQ/daphne-firmware/blob/release/self-trigger-2026.08.24/Memory_Map.md)
- [full-stream map](https://github.com/marroyav/daphne-fullstream-firmware/blob/release/fullstream-2026.08.24/Memory_Map.md)

### Windows shared by both modes

| Base | Block | Used by these tests |
|---|---|---|
| `0x80000000` | AFE SPI/control | configuration and readback |
| `0x84000000` | timing endpoint | clock source, locks, endpoint state |
| `0x88000000` | frontend/alignment | alignment and spy-trigger control |
| `0x8C000000` | DAC SPI | analog configuration |
| `0x90000000` | spy buffers | waveform capture |
| `0x94000000` | board control | fan, bias, mux, LEDs, version |
| `0x98000000` | Hermes/10G sender control | transport control; not the threshold bank |
| `0x9C000000` | board I2C window | clock chip and board I2C devices |
| `0xA0000000` | output buffer | record/transport observation |

### Self-trigger-only meanings

| Address | Meaning |
|---|---|
| `0x94000020`–`0x94000048` | channel enables and self-trigger control fields |
| `0xA0010000` onward | per-channel threshold, record, busy, and full counters |

The live self-trigger diagnostic counters are 16 bits, presented as
zero-extended 64-bit low/high register pairs. They wrap after 65,535. To clear
all counters, write `1` to `0x94000038` bit 0, verify zero readback, then write
`0` so counting resumes. Setting one threshold to `0x0FFFFFFF` disables that
channel and clears its trigger, record, busy-drop, and full-drop counters; use
`0x94000038` to clear its packet counter.

### Full-stream-only meanings

| Address | Meaning |
|---|---|
| `0x94000020`–`0x94000024` | readable legacy channel-enable registers; not consumed by the active full-stream datapath |
| `0xA0010000` onward | input mux selection for the streaming outputs |

The timing window used by the read-only checker is:

| Address | Access | Meaning |
|---|---|---|
| `0x84000000` | R/W | bit 2 selects local (`0`) or endpoint (`1`) clock |
| `0x84000004` | R/O | bits 1:0 are the two MMCM lock flags |
| `0x84000008` | R/W | endpoint reset and 16-bit address |
| `0x8400000C` | R/O | bit 4 timestamp-valid; bits 3:0 endpoint state |

Use the reviewed QA client or timing checker for normal tests. Raw `devmem`
writes bypass identity checks, evidence capture, and configuration comparison;
they are for controlled debugging only.
