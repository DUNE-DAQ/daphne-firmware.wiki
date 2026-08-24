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

The canonical detailed map is
[Memory_Map.md](https://github.com/DUNE-DAQ/daphne-firmware/blob/main/Memory_Map.md).
This table is the operator-level index:

| Base | Block | Used by these tests |
|---|---|---|
| `0x80000000` | AFE SPI/control | configuration and readback |
| `0x84000000` | timing endpoint | local/timing-source, locks, endpoint state |
| `0x88000000` | frontend/alignment | alignment and spy-trigger control |
| `0x8C000000` | DAC SPI | analog configuration |
| `0x90000000` | spy buffers | waveform capture |
| `0x94000000` | board control | fan, bias, mux, LEDs, version, enables |
| `0x98000000` | trigger control | self-trigger settings/counters |
| `0x9C000000` | PS I2C window | clock chip and board I2C devices |
| `0xA0000000` | output buffer | record/transport observation |
| `0xA0010000` | thresholds | per-channel self-trigger thresholds |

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
