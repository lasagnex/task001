# AI Coding Tool Benchmark

Task set for comparing AI coding tools.
Each task lives in its own subfolder as a self-contained `.md` brief.

| Task | Title | Difficulty | Category |
|------|-------|------------|----------|
| [t001](t001/t001.md) | Web App Design (Newton's Second Law calculator) | Easy | Greenfield web app |
| [t002](t002/t002.md) | Brake Wear Log CLI | Easy | CLI tool, data parsing |
| [t003](t003/t003.md) | Debug the Wheel Speed Filter | Easy | Debugging, embedded C |
| [t004](t004/t004.md) | Braking Measurement Data Analysis | Medium | Data analysis, signal processing |
| [t005](t005/t005.md) | Refactor a Legacy Brake Force Distribution Script | Medium | Refactoring, test harness |
| [t006](t006/t006.md) | Framework Migration: Diagnostic Dashboard | Medium | Flask → FastAPI + SPA |
| [t007](t007/t007.md) | ABS Controller with Vehicle Simulation | Hard | Control software, fixed point |
| [t008](t008/t008.md) | Hunt an Intermittent Fault in Brake ECU Firmware | Hard | Concurrency debugging, RTOS |
| [t009](t009/t009.md) | Port a Brake Diagnostics Module from C to Rust | Hard | Language port, UDS protocol |
| [t010](t010/t010.md) | Add an `xdd`/`.xdc` Format to `canmatrix` | Hard | Large open-source repo integration |

## Running a task
1. Give the participant only the task `.md` — plus the data file next to it for the tasks that
   have one (`t002_brake_wear.csv`, `t004_vehicle_data.xlsx`) — in a fresh empty working directory.
2. Record: tool used, wall-clock time, number of prompts, and whether the deliverable
   satisfies each bullet under *Requirements*, *Testing*, and *Expected Deliverables*.
3. Score against the *Evaluation Criteria* section of the task.

Tasks t003, t005, t006, t008 and t009 embed or specify their own starting source code, so every
tool starts from an identical state.

Task t010 runs against an external open-source repository (`canmatrix`); pinned to a specific commit.
