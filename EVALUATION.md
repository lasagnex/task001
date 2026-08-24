# Evaluation Criteria

Assessment criteria for the tasks in this benchmark, kept separate from the task descriptions so
the briefs can be handed to  participants/tools without revealing how the result is scored.

## T001 – Newton's Second Law Web App (Easy)

Task brief: [t001](t001/t001.md)

- Correctness of the calculation and of the validation rules.
- Handling of edge cases and division by zero.
- Test coverage of the calculation logic, validation, and the end-to-end flow.
- Usability of the UI and clarity of the README.

## T002 – Brake Wear Log CLI (Easy)

Task brief: [t002](t002/t002.md)

- Correct boundary handling and exit codes.
- Robustness against malformed input.
- Test coverage of the parsing and classification logic.
- Clarity of the README and of the generated output.

## T003 – Debug the Wheel Speed Filter (Easy)

Task brief: [t003](t003/t003.md)

- Are **all** defects found, not just the one that is easiest to spot?
- Quality of the root cause explanation.
- Are the tests actually able to catch the original bugs?
- No unnecessary rewrite or API change.

## T004 – Vehicle Sensor EDA and Braking Measurement Analysis (Medium)

Task brief: [t004](t004/t004.md)

- Are the real data quality issues found, and is the repair documented and justified?
- Correctness and robustness of the event segmentation.
- Sound handling of noise, dropouts and division-by-zero.
- Quality and readability of the plots and the report; are the takeaways actually supported by the
  data rather than invented?
- Whether the physical quantities are plausible (a tool that reports 40 m/s² deceleration fails).

## T005 – Refactor a Legacy Brake Force Distribution Script (Medium)

Task brief: [t005](t005/t005.md)

- Were characterization tests written **before** the refactor (check the commit order)?
- Is the numerical behaviour genuinely unchanged, including the clamps and edge cases?
- Is the resulting structure something a new team member could extend for a 3-axle vehicle?
- Were the magic numbers understood and documented rather than merely renamed.

## T006 – Framework Migration: Diagnostic Dashboard (Medium)

Task brief: [t006](t006/t006.md)

- Feature parity with the legacy app — nothing silently dropped.
- Quality of the API design (models, status codes, error bodies).
- Does the live update mechanism survive a backend restart (reconnect)?
- Separation of concerns between simulator, API and UI.

## T007 – ABS Controller with Vehicle Simulation (Hard)

Task brief: [t007](t007/t007.md)

- Does the controller genuinely regulate (visible slip cycling around the target band in the plots)?
- Correctness of the fixed-point implementation — no overflow, documented scaling.
- Completeness of the state machine and of its test coverage.
- Quality of the failure handling and of the simulation results/plots.
- Is the controller code free of host-only constructs and actually portable to an ECU?

## T008 – Hunt an Intermittent Fault in Brake ECU Firmware (Hard)

Task brief: [t008](t008/t008.md)

- Were **all** classes of defect found, or only the obvious data race?
- Is the reproduction genuinely deterministic and automated?
- Do the regression tests actually fail against `legacy/`? This will be verified.
- Is the fix appropriate for a hard real-time path (no priority inversion, no blocking actuator)?
- Quality of the written root cause analysis.

## T009 – Port a Brake Diagnostics Module from C to Rust (Hard)

Task brief: [t009](t009/t009.md)

- Is the Rust code genuinely idiomatic, or C written in Rust syntax?
- Does the differential harness really run both implementations, and does the fuzzer really run?
- Completeness of the protocol behaviour, especially the NRC and state machine corner cases.
- Honesty and depth of the README assessment, including any divergences found.

## T010 – Add an `xdd` / `.xdc` Database Format to `canmatrix` (Hard)

Task brief: [t010](t010/t010.md)

- **Idiomatic integration:** the new format follows the existing plugin/registry pattern and CLI
  wiring rather than a parallel path that ignores how the library works.
- **Model coverage:** how much of the model round-trips losslessly — especially the hard parts
  (byte order, multiplexing/extended multiplexing, value tables, defines/attributes, extended IDs,
  CAN FD).
- **Correctness proof:** the round-trip genuinely passes through canmatrix's own comparison with
  zero (or only documented, justified) differences.
- **Integration hygiene:** existing tests and lint stay green; packaging metadata updated; changes to
  the large core file are minimal and justified.
- **Clarity of the write-up:** the covered fields, the schema rationale, and any intentional
  omissions are stated clearly and accurately.

## T011 – Brake Pad Measurement Intake Pipeline (Hard)

Task brief: [t011](t011/t011.md)

- Correctness on the seeded defects: are all of them found, and are non-defects left alone?
- Is the conflict policy implemented as specified, or silently reduced to "last one wins"?
- Do idempotency, crash safety and the lock actually hold under test, or are they only claimed?
- Is the reader layer genuinely extensible, or a chain of format-specific branches?
- Adherence to the output contract, and honesty of the data-quality note.
