---
name: mps
description: Use when working with Aria Machine Perception Services (MPS) — cloud-based processing of Aria VRS recordings for SLAM trajectories, hand tracking, semi-dense point clouds, and online calibration. Covers the aria_mps CLI, single and multi-sequence processing, output formats, data lifecycle, loading MPS results with ProjectAriaTools, and reporting a failed run to Meta (debug sharing). Use whenever the user mentions MPS, aria_mps, SLAM processing, cloud hand tracking, trajectory generation, submitting VRS files for processing, or wants help from the Aria team with an MPS failure.
---

# Machine Perception Services (MPS)

MPS is a cloud-based post-processing service for Aria recordings. You submit VRS files via the `aria_mps` CLI, MPS runs proprietary Spatial AI algorithms, and you download the derived outputs (trajectories, point clouds, hand tracking). The data is only used to serve requests — not accessible to Meta researchers.

## How to Use This Skill

This skill teaches concepts and capabilities. For details, use the authoritative sources:

- **CLI**: `aria_mps --help`, `aria_mps single --help`, `aria_mps multi --help`
- **Data formats, coordinate conventions, CSV columns**: https://facebookresearch.github.io/projectaria_tools/gen2/technical-specs/mps/data_formats
- **CLI workflow details**: https://facebookresearch.github.io/projectaria_tools/gen2/technical-specs/mps/mps_cli_guide
- **Service versions and algorithm details**: https://facebookresearch.github.io/projectaria_tools/gen2/ark/mps/mps_versioning
- **Benchmarks and performance**: https://facebookresearch.github.io/projectaria_tools/gen2/technical-specs/mps/benchmarks/performance
- **Python API for loading results**: Read `help(projectaria_tools.core.mps)` or `MpsPyBind.h` in the cloned repo. See the projectaria-tools skill.

## Installation

- **Install**: `pip install projectaria-mps` (automatically includes `projectaria-tools` and `projectaria-vrs-health-check`)
- **CLI command**: `aria_mps`
- **Auth**: On first run, authenticate with your Project Aria account. Tokens are cached in the system keychain for subsequent runs.
- **Configuration**: `$HOME/.projectaria/mps.ini` — concurrency, chunk sizes, retry logic.
- **Docs**: https://facebookresearch.github.io/projectaria_tools/gen2/ark/mps/start

## Capabilities Overview

### Services

MPS provides three services. Services are independent — you can request any combination. VRS health check runs automatically before processing.

- **SLAM**: 6DoF trajectory (open-loop VIO + closed-loop bundle-adjusted, both at 1kHz), semi-dense point cloud, time-varying sensor calibration. Requires CV cameras + IMU.
- **Multi-SLAM**: Processes multiple recordings of the same physical space together to produce outputs in a shared coordinate frame. Use when you need spatially aligned trajectories and point clouds across devices.
- **Hand Tracking**: 21 hand landmark positions, 6DoF hand-to-device transform, wrist and palm normals, per-frame confidence. Requires CV cameras ≥10fps + IMU.

Check the versioning docs for current service versions and the benchmarks page for accuracy metrics.

### Processing Modes

- **Single** (`aria_mps single`): Process recordings independently. When pointed at a directory, recursively discovers all VRS files and processes concurrently (default 25, configurable up to 100).
- **Multi** (`aria_mps multi`): Process multiple recordings together for Multi-SLAM in a shared coordinate frame.
- **`--features`**: Select specific services (e.g. `SLAM`, `HAND_TRACKING`). Default: all applicable.
- **`--force`**: Bypass deduplication cache and reprocess.
- **`--no-ui`**: Headless mode for scripted/automated pipelines.
- **`--report-on-failure`** (only with `--no-ui`): if the run fails or is interrupted after a successful login, send a debug report to Meta without asking. A failed login sends nothing. Use it only when the user asked for unattended reporting (see **Reporting a Problem to Meta** below).

### Processing Pipeline

The CLI executes stages sequentially: status check → health check → encryption → upload (resumable within 24h) → server processing → download. Quitting after upload lets processing continue in the background — results download automatically when you rerun.

## Output Structure

Results are saved alongside the input VRS file in a sibling folder. The structure includes separate directories for each service (slam/, hand_tracking/) plus a VRS health check report. Each service folder contains data files (CSV/JSON) and a `summary.json` with quality metrics.

See the data formats docs for exact CSV column definitions, coordinate conventions, and timestamp semantics.

### Key Concepts for Working with Outputs

- **Closed-loop vs open-loop trajectory**: Closed-loop is drift-corrected via loop closure — use for research. Open-loop is VIO-only — good local accuracy but drifts over time.
- **Coordinate frames**: Closed-loop trajectory is in a gravity-aligned world frame. Hand tracking is in device frame. Combine them via matching timestamps.
- **Timestamps**: `tracking_timestamp_us` (device clock, monotonic, stable) is for time calculations. `utc_timestamp_ns` (wall clock) is NOT monotonic — avoid for durations.
- **`graph_uid`**: Identifies the world coordinate frame. Data sharing the same `graph_uid` is spatially consistent.
- **`quality_score`**: Per-pose confidence (0–1). Filter low-quality poses for downstream use.
- **Semi-dense point cloud**: Join observations to points via `uid` for per-frame 2D-3D correspondences.

## Data Lifecycle

- **Uploaded VRS**: Stored up to 30 days, then auto-deleted
- **MPS outputs**: Available for re-download for 30 days
- **Access**: Only the requesting account can download
- **Deduplication**: Same VRS file hash returns cached results. Use `--force` to bypass.

## On-Device vs Cloud Processing

On-device eye gaze and VIO are embedded in the VRS during recording (accessible via PAT Tutorial_7 for hand tracking and Tutorial_6 for VIO; eye gaze is Tutorial_8). Cloud MPS produces substantially better results using offline algorithms — higher accuracy for both SLAM and hand tracking. See the benchmarks page for quantitative comparisons.

## ⛔ MANDATORY: Troubleshooting

**When any MPS command fails, returns unexpected output, or produces low-quality results, you MUST consult this section and the official troubleshooting page BEFORE attempting your own diagnosis.** This is not optional. MPS failures have MPS-specific root causes (health check rejections, insufficient recording length, coordinate frame mismatches) that generic debugging will misdiagnose.

Anti-patterns:

- ❌ "I think I know what's wrong" — check the list below and the official page first; your guess wastes the user's time when the documented fix is right here.
- ❌ "Let me try reprocessing" — understand WHY it failed first. Blindly rerunning with `--force` wastes upload time and quota.
- ❌ "This looks like a generic upload/network error" — MPS has specific retry and resumable upload logic. Check the CLI guide before improvising.

**Official troubleshooting page**: https://facebookresearch.github.io/projectaria_tools/gen2/ark/support/mps — covers symptoms not listed below.

### Common Issues

- Check `summary.json` for per-service status (SUCCESS/WARNING/ERROR) and quality metrics
- MPS requires a valid VRS health check — fix health check issues first
- Short recordings (<30s) may lack enough data for SLAM loop closure
- Featureless environments, pure rotation, or extreme motion blur degrade SLAM quality
- A failure the user cannot fix, or one that persists after the fixes above: offer a debug report (see below)

### Reporting a Problem to Meta (Debug Sharing)

From MPS CLI 1.5.0, the CLI itself files a debug report with the Aria team, carrying what support needs. The UI shows a **Get help** banner when a recording fails for a reason the user cannot fix; offer a report then, or whenever the user wants help from the Aria team.

- **Ask the user first.** A report sends their MPS CLI logs (including earlier runs; the logs hold recording file paths, so usually their username), their `mps.ini` and `projectaria.ini`, tool versions and machine details, each recording's request status and ids, and its VRS health check. Never send one, or pass `--report-on-failure`, without their explicit OK.
- **In the UI** (the user's own terminal): press `r` (**Get help**), or select **Get help** on the banner. The user describes the problem, reviews what the report uploads, and selects **Send report**. They must be logged in.
- **With `--no-ui`** (how an agent usually runs the CLI): after a successful login, when a recording fails for a reason the user cannot fix, the CLI crashes, or the run is stopped with Ctrl-C, the CLI collects a report and asks `Send it to Meta?` at a terminal. A failed login creates no report. With no terminal to ask on, it keeps the report unsent and prints where.
- **`--report-on-failure`**: sends without asking, for unattended pipelines the user set up this way. Adding the flag is the user's consent, so never add it on your own.
- **`aria-debug-report drain` sends every report kept on this computer**, from any Project Aria tool, including reports kept without asking. Agreement to send one report is not agreement to send the rest: tell the user it sends everything that is waiting, and run it only with their OK for all of it.
- **Recordings are never part of a report.** When recordings failed after they were uploaded, the CLI also offers to share them as a separate choice: MPS processes them again and, if they fail again, Meta keeps a decrypted copy of each to investigate. In a Multi-SLAM run the whole group is shared, not just the recording that failed, so name every recording in the group when you ask. Share them only when the user explicitly agrees to that scope.
- **After**: the CLI shows the report's bug id. The user quotes it when they email AriaOps@meta.com. A report the user asked to send that could not be sent is kept and goes out the next time the MPS CLI starts and logs in; that automatic retry never sends a report kept without asking.

Reference: https://facebookresearch.github.io/projectaria_tools/gen2/ark/support/mps
