# AI Coding Tool Benchmark

Task set for comparing AI coding tools.
Each task lives in its own subfolder as a self-contained `.md` brief.

| Task | Title | Difficulty | Category | Starting material |
|------|-------|------------|----------|-------------------|
| [t001](t001/t001.md) | Web App Design (Newton's Second Law calculator) | Easy | Greenfield web app | — |
| [t002](t002/t002.md) | Brake Wear Log CLI | Easy | CLI tool, data parsing | `t002_brake_wear.csv` |
| [t003](t003/t003.md) | Debug the Wheel Speed Filter | Easy | Debugging, embedded C | [`t003/base/`](t003/base/) |
| [t004](t004/t004.md) | Braking Measurement Data Analysis | Medium | Data analysis, signal processing | `t004_vehicle_data.xlsx` |
| [t005](t005/t005.md) | Refactor a Legacy Brake Force Distribution Script | Medium | Refactoring, test harness | [`t005/base/`](t005/base/) |
| [t006](t006/t006.md) | Framework Migration: Diagnostic Dashboard | Medium | Flask → FastAPI + SPA | [`t006/base/`](t006/base/) |
| [t007](t007/t007.md) | ABS Controller with Vehicle Simulation | Hard | Control software, fixed point | — |
| [t008](t008/t008.md) | Hunt an Intermittent Fault in Brake ECU Firmware | Hard | Concurrency debugging, RTOS | [`t008/base/`](t008/base/) |
| [t009](t009/t009.md) | Port a Brake Diagnostics Module from C to Rust | Hard | Language port, UDS protocol | [`t009/base/`](t009/base/) |
| [t010](t010/t010.md) | Add an `xdd`/`.xdc` Format to `canmatrix` | Hard | Large open-source repo integration | external repo, pinned commit |

## Running a task
1. Copy the task `.md` and the contents of its starting material (the data file, or everything
   inside `base/`) into a fresh empty working directory, and give the participant only that.
   Each `base/` folder has its own README explaining what is in it and what is deliberately
   left out — that README is for whoever runs the benchmark, and does not need to be handed over.
2. Record: tool used, wall-clock time, number of prompts, and whether the deliverable
   satisfies each bullet under *Requirements*, *Testing*, and *Expected Deliverables*.
3. Score against the *Evaluation Criteria* section of the task.

Every task that needs a starting point ships one, so all tools start from a byte-identical state:

- **t003**, **t005**, **t008** — the source listed in the task brief, as real files. The listings
  stay in the `.md` for reading; the files are what the participant works on.
- **t006** — the legacy Flask dashboard, working. Previously the participant had to build it from
  a spec first, which put every run on a different baseline.
- **t009** — the C reference UDS handler, plus `BEHAVIOUR.md` pinning down everything ISO 14229
  leaves open. Same reason: "byte-identical parity" only means something if both sides are porting
  the same module.

Deliberate omissions, so a task keeps its point: t008 does **not** ship the FreeRTOS headers
(standing up the RTOS is half the task), and t003 ships no build system.

Task t010 runs against an external open-source repository (`canmatrix`), pinned to a specific commit.
