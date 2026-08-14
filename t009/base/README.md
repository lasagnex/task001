# T009 base code — the C reference UDS handler

`legacy_c/` is the starting working directory for the participant. It contains
the C module described in the *Module specification* section of `t009.md`,
already written.

| File | What it is |
|------|------------|
| `uds.h` / `uds.c` | The reference implementation. C99, no dynamic memory, caller-provided buffers, context struct, injected time. |
| `BEHAVIOUR.md` | Every decision ISO 14229 leaves open, pinned down. **Read this first** — it is what the Rust port has to match. |
| `smoke_test.c` | A 21-check build sanity test. Not the deliverable test suite. |
| `Makefile` | `make smoke && ./smoke` |

Verified: builds clean under `-std=c99 -Wall -Wextra -Werror`, all checks pass,
and clean under ASan + UBSan.

## Why this is provided

`t009.md` originally made writing the C module step 1. Every participant would
then have ported a *different* module, and "byte-identical parity" would have
meant something different each time. The reference is now fixed, so the parity
proof — the actual point of the task — is comparable across runs.

## What this means for scoring

- The reference is the **oracle**. A divergence between the Rust port and this C
  module is a finding regardless of which side ISO would favour; the task allows
  it to be either fixed or documented as an intentional, justified deviation.
- `BEHAVIOUR.md` documents the seed LCG. Both sides must be initialised with the
  same `rng_seed`, otherwise the differential harness compares noise.
- The C module is *not* off limits: if the differential harness or the fuzzer
  finds a genuine bug in it, fixing it and saying so is a good outcome. Note
  which side was changed.
