# Build and source checks

These checks are for firmware developers. They do not replace board tests.

## Self-trigger: fast vendor-neutral checks

```bash
./scripts/fusesoc/refresh_cores.sh
git diff --exit-code -- daphne-ip.core daphne-ip-export.core
python3 scripts/check_documentation.py
python3 scripts/check_register_map.py
./scripts/fusesoc/run_logic_test.sh --suite all-local
./scripts/formal/run_formal.sh --suite all-local
```

Good result: every smoke target and every formal proof/cover job reports
`PASS`.

## Full-stream: fast vendor-neutral checks

```bash
./scripts/fusesoc/refresh_cores.sh
git diff --exit-code -- cores/generated/daphne-fullstream-ip.core
python3 scripts/check_documentation.py
python3 scripts/check_register_map.py
./scripts/fusesoc/run_logic_test.sh
./scripts/formal/run_formal.sh
```

The logic suite checks the fan monitor and implemented board-control
write/readback registers. Formal checks current extracted contracts and
boundaries. Neither proves the complete imported datapath.

## Vivado build on Cooper

Use a clean checkout and a short path:

```bash
source /tools/2026.1/Vitis/settings64.sh

BUILD_SHA=$(git rev-parse --short=7 HEAD)
export DAPHNE_BOARD=k26c
export DAPHNE_GIT_SHA="$BUILD_SHA"
export DAPHNE_MAX_THREADS=8
export DAPHNE_OUTPUT_DIR="$PWD/xilinx/output-$BUILD_SHA"

./scripts/fusesoc/refresh_cores.sh
python3 scripts/check_documentation.py
python3 scripts/check_register_map.py
./scripts/fusesoc/preflight_vivado_build.sh
./scripts/fusesoc/build_platform.sh
./scripts/fusesoc/check_build_outputs.sh \
  "$DAPHNE_OUTPUT_DIR" "$BUILD_SHA"
```

Both Linux build flows package their overlay automatically. Run the mode's
packaging script separately only to recover when Vivado completed but overlay
packaging did not.

The release checker must confirm timing closure, no error-level DRC findings,
no bus-skew violation, zero routing errors, valid archives, and expected
artifacts.

## Read the warnings

Keep complete reports and state separately:

- timing and hold slack;
- DRC errors/critical findings;
- routing errors;
- CDC and methodology critical classifications;
- Ethernet IP license state;
- power estimate and confidence;
- hardware tests still required.

## Code readability rules

- One process owns each register.
- Synchronize asynchronous inputs explicitly.
- Use descriptive names and include units where useful.
- Put the register map next to its implementation.
- Make reserved and unknown reads deterministic.
- Keep protocol handling separate from board behavior when practical.
- Test reset values, writes/readbacks, ignored writes, and boundaries.
- Explain why a constraint exists, not the editing history.

Historical investigations belong in Git history or clearly marked historical
pages, not in the operator path.
