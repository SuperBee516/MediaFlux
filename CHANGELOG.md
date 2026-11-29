# MediaFlux Changelog

All notable changes to MediaFlux are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.9.5] - 2026-11-29

### Added

- Added a preferred drive rule for automatic keepers in Library Analyzer exact duplicates. Copies on the selected drive are favored when a group spans drives, while existing keeper rules remain in effect when copies share a drive.

## [1.9.4] - 2026-11-23

### Fixed

- Kept managed FFmpeg binaries in persistent storage across Velopack updates and migrated existing install-local binaries when available.
- Restored FFmpeg installation downloads by using Gyan's versioned GitHub release asset with the pinned SHA-256.

## [1.9.3] - 2026-11-23

### Added

- Added File View and Folder View to the Encode queue, with folder search, multi-folder selection, and combined output estimates.
- Added sorting for queue status, folder size, and estimated output totals.

### Maintenance and Compatibility

- Corrected eligible tolerant recovery of damaged stereo AAC sources with a targeted stereo pass-through filter, preventing the observed FFmpeg audio-filter negotiation and resampler failure.
- Preserved normal healthy-source encoding behavior and source-retention policy.

## [1.9.2] - 2026-10-14

### Maintenance and Compatibility

- Consolidated obsolete Legacy Numeric internal terminology under Manual Numeric.
- Preserved the Automatic and Manual quality modes, Manual CQ/CRF encoding behavior, and Automatic target-bitrate encoding behavior.
- Maintained historical application settings and saved-job compatibility, production-plan fingerprints, and headless JSON compatibility.
- Added regression coverage for historical configuration restoration and numeric-quality handling.

## [1.9.1] - 2026-10-13

### Added

- Added support for isolated GUI UserData profiles, with profile data kept separate from normal application data.
- Documented isolated GUI profile usage and added regression coverage for profile isolation and startup command routing.

### Improved

- Improved GUI and headless startup command classification so GUI `--user-data` arguments coexist with saved-job headless commands.
- Added explicit validation for GUI `--user-data` arguments, preventing malformed profile selections from silently falling back to the normal profile.

## [1.9.0] - 2026-10-10

### Added

- Added a dedicated Encoding Options tab and a five-choice quality preference selector.
- Routed supported fixed-quality saved jobs through Encoding Engine V2; adaptive and unsupported configurations continue to use V1.

### Improved

- Consolidated queue output sizing into one Estimated Output presentation with savings information, and migrated saved layouts to the canonical column.
- Kept Queue and Encoding Controls responsive across window sizes.
- Restored fast estimate refreshes, refreshed estimates when quality or encoder presets change, and improved same-codec Source Adaptive estimate bounds while reducing unnecessary Inspector probing.
- Clearly positive adaptive candidates can finish sampling after seven regions; non-positive or inconclusive cases retain full-nine evidence.
- Improved encode fallback behavior. Recommendations remain advisory and do not prevent starting an encode.

### Reliability

- Corrected adaptive sample seeks for sources with a non-zero video start and added duration validation against the available source-video interval.
- Require reliable complete evidence that all acceptable candidates miss the storage objective before skipping production encoding; actual output-size validation remains authoritative before promotion.
- Persist V2 history and statistics through the shared lifecycle exactly once, and improve isolation and lifecycle handling for headless saved-job execution.

### Notes

- Estimated output size is advisory and can vary with source complexity and encoder behavior.

## [1.8.0] - 2026-10-03

### Added

- Added optional adaptive quality selection for Storage Savings Mode. Eligible automatic HEVC jobs compare a bounded set of quality samples and start a full encode only when a candidate is projected to meet the configured storage target.
- Added sample comparison tools for reviewing candidate clips and projected sizes before choosing encoding settings.

### Improved

- Improved Storage Savings estimates and ensured completed encodes meet the actual output-size contract before an output is promoted.
- Improved FFmpeg audio timestamp failure diagnostics and encode/job lifecycle reporting.

## [1.7.3] - 2026-09-27

### Added

- Added **Add Selected to Encode Queue** to the Library Analyzer Files context menu for sending eligible indexed files to the encode queue.

### Fixed

- Kept the Library Analyzer toolbar and Files context-menu queue commands synchronized for the same effective selection, including right-click selection behavior.

## [1.7.2] - 2026-09-27

### Fixed

- Corrected FPS, Video bitrate, and Bit depth in the normal Library Analyzer Indexed Files view when that metadata is already in the catalog; no re-analysis is required. Video bitrate remains the selected video stream's bitrate and stays unavailable when that value is unknown, rather than using Total bitrate.
- Kept queue estimate summaries stable while rows are encoding or analyzing. Available partial estimates remain visible, temporary status labels no longer clear valid estimates, and queues with no eligible estimates now say so.
- Hardened exact-duplicate member refresh during selection changes and form closure. Refresh failures are handled without escaping the selection event, and the selected group's members update more reliably.

## [1.7.1] - 2026-09-27

### Fixed

- Fixed an upgrade-related startup failure when previously configured FFmpeg and FFprobe executables could no longer be resolved. MediaFlux now starts normally and keeps media operations unavailable until the tools are restored through the existing Install, Locate, or Settings workflow.
- Made Library Analyzer metadata probing handle unavailable FFprobe safely, reporting probe failures without terminating application startup or analyzer construction.

## [1.7.0] - 2026-09-27

### Advanced Media Search

- Added catalog-backed Advanced Search to Library Analyzer's Files view, combining Quick Filters with detailed conditions for codec, resolution, frame rate, selected-video-stream bitrate, bit depth, scan type, HDR/SDR, audio and subtitle properties, and file and location facts.
- Added Saved Searches, technical video columns, asynchronous and cancelable searches, and an explicit handoff for selected visible Files-grid rows to the Encode Queue.
- Improved search responsiveness for large catalogs. Existing libraries can enrich technical metadata in the background without rebuilding the catalog; additional technical matches may appear as enrichment completes.
- Kept video bitrate distinct from total/container bitrate. Video bitrate uses a positive bitrate reported for the selected video stream by FFprobe; when that value is unavailable, the property remains Unknown.
- Prevented attached cover-art streams from being treated as the primary video and rejected stale metadata results when the indexed file identity changes.

### Encoding Reliability and Recovery

- Improved source-recovery eligibility, cancellation, and diagnostics, including clearer FFmpeg failure details across recovery attempts.
- Corrected target-size precedence in automatic encoding and NVENC software-frame fallback reconfiguration.
- Improved benchmark validation and FFmpeg compatibility diagnostics.

## [1.6.4] - 2026-09-24

### Encoding Reliability

- Corrected NVENC runtime capability probes to use supported frame dimensions, avoiding false reports that H.264 or HEVC NVENC is unavailable on capable systems.
- Use the same runtime capability check before Library Analyzer and normal encoding workflows start an NVENC encode, and provide actionable diagnostics when a requested encoder is unavailable.
- Added focused coverage for capability classification, cache behavior, encoder gating, and live NVENC workflows.

## [1.6.3] - 2026-09-24

### Library Analyzer

- Made scheduled maintenance more dependable across application restarts, missed schedule times, daylight-saving changes, encoding conflicts, and multiple due locations. Maintenance history now records the scheduled occurrence and clearer reasons for runs that wait, defer, skip, fail, or find a location unavailable.
- Added a guided schedule editor with a live schedule summary and Quick Scrub options, plus a clearer maintenance workspace with per-location details and readable run history.
- Dispose the maintenance tooltip with the Library Analyzer form to avoid retaining its native UI resource after the form closes.
- Expanded duplicate-family comparison with navigation between eligible families and the ability to change the keeper from the comparison view.

### Encoding Reliability

- Check NVENC runtime availability before encoding and report when the installed driver cannot support the FFmpeg build's NVENC API, with guidance for resolving the issue.

### Queue Workspace

- Improved queue workspace sizing, responsive layout, and settings persistence. Source file size can now be sorted from the queue's size columns.
- Refined first-run encoding defaults, including Automatic quality, Auto output container, and source-aware target sizing, while preserving existing saved preferences.

## [1.6.2] - 2026-09-23

### Main Window

- Replaced the large progress panel with a compact status bar for encoding, audio, and background queue work, showing progress and ETA when available.

### Library Analyzer

- Added Families comparison against the designated keeper, clearer keeper and candidate roles, and immediate presentation refresh when changing the keeper.
- Improved contrast for Families warning text.

## [1.6.1] - 2026-09-23

### Fixed

- Improved queue-selection responsiveness by using retained and cached metadata for interactive previews while advisory quality probing runs in the background.
- Reduced duplicate queue-selection updates and overlapping same-row advisory preview requests.
- Fixed staged repaint artifacts in Plan & Analysis by batching selection updates and compositing its encoding-plan section while preserving frozen-plan and presentation-cache behavior.

## [1.6.0] - 2026-09-23

### Queue Workspace

- Redesigned the encoding queue as an operational workspace with Total, Ready, Running, and Attention summaries and a consolidated Queue Inspector.
- Added Summary, Plan & Analysis, Media, and Diagnostics & Logs inspector views, plus customizable columns with persisted visibility, widths, and order.
- Improved source-size-to-estimate presentation and protected active queue rows from accidental removal.

### Search & Operational Views

- Added filename/path search and All, Ready, Running, Attention, Encode, Skip, and Review views, with a visible `Showing X of Y` count.
- Kept presentation filtering independent of queue eligibility and execution order.

### Execution Order & Priority

- Added stable logical execution ordering independent of grid sorting and filtering; Start Queue and Start Selected follow that order.
- Preserved execution order through queue import/export and saved jobs, and added the Order column and Queue Priority commands: Encode Next, Move to Top, Move Up, Move Down, and Move to Bottom.
- Added multi-selection block moves and safe active-run reprioritization limited to undispatched jobs.

### Reliability

- Prevented estimate and recommendation refreshes from overwriting active encode or recovery state.
- Added synchronized dispatch, reorder, append, retry, duplicate-removal, and admission-closing operations, including safe ownership of appends racing queue completion.
- Stabilized queue concurrency handling and UI regression coverage.

## [1.5.10] - 2026-09-22

### Encoding Insights

- Added advisory Encode, Skip, and Review recommendations with estimated savings, confidence, quality-risk context, and clear reasons.
- Added an Encoding Results dashboard for size and ETA prediction accuracy across comparable encoding cohorts.

### Prediction Calibration

- Added versioned adaptive calibration of historical output-size predictions, with separate training and evaluation evidence, effectiveness safeguards, and harmful-calibration suppression. Calibration affects estimates only; it does not change encoding settings or FFmpeg execution.

### Encoding Estimates and Stability

- Improved Source Adaptive output-size estimates for same-codec, unchanged-resolution jobs, including a measured-source-bitrate ceiling on optimistic estimates.
- Stabilized the Encoding Plan display during background updates to prevent continuous repainting and visible jitter.

### Storage and Updater Compatibility

- Preserved custom storage locations across restarts and updater replacement, and moved default backups outside the UserData folder.
- Added safe, copy-only migration of backups from former default locations without overwriting existing archives or removing source copies.

## [1.5.9] - 2026-09-22

### Source Adaptive Quality

- Simplified Automatic · Source Adaptive quality configuration to one authoritative five-level preference: Smaller File, Efficient, Balanced, High Quality, or Maximum Quality.
- Removed contradictory automatic quality selections while retaining manual quality and explicit target-size behavior in their appropriate modes.
- Fixed Automatic · Source Adaptive output estimates so they follow the resolved adaptive CRF/CQ/ICQ decision for each source.
- Refreshed estimates now propagate through per-file savings, Encode/Skip recommendations, and queue totals.

## [1.5.8] - 2026-09-21

### AI Runtime Dashboard

- Modernized the AI Runtime Dashboard with a professional card-based layout, clearer Ready/Idle/Active/Attention/Error states, and improved resizing and DPI behavior.
- Added persistent capability and configuration visibility while idle, clearer hardware/runtime/backend information, live AI session performance telemetry, and a bounded last-session summary.
- Improved benchmark, health, and diagnostics presentation with direct Benchmark Manager and diagnostics actions.
- Corrected idle AI health semantics so an inactive session is not reported as unhealthy solely because validation is disabled.
- Fixed an intermittent Library Analyzer UI lifecycle failure where asynchronous refresh errors could attempt to display a dialog after form teardown.

## [1.5.7] - 2026-09-21

### Highlights

- Added guided FFmpeg setup, managed provisioning, existing-installation location, and reinstall support.
- Strengthened FFmpeg/FFprobe installation validation and capability refresh behavior.
- Improved damaged-source recovery, degraded salvage, source protection, and Job History outcomes.
- Improved FFmpeg diagnostics and timeline reconstruction correctness.

### FFmpeg Setup

- Added pinned package verification with SHA-256 validation, cancellable installation progress, and Settings status reporting.
- FFmpeg and FFprobe must come from the same installation; setup does not download at startup or modify PATH.

### Recovery and Reliability

- Improved source corruption detection, recovery/remux validation, degraded salvage, and terminal status persistence.
- Disk-full evidence, hardware acceleration, downstream encoder failures, and DTS validation are classified more accurately.

### Validation

- Release test suite: 1387/1387 passed.
- Release build: 0 warnings, 0 errors.

## [1.5.6] - 2026-09-19

### AI Restoration

- Added guided detection and installation of the pinned official Real-ESRGAN NCNN/Vulkan Windows package with SHA-256 verification.
- Added managed installation, automatic rediscovery, existing-installation location, readiness reporting, contextual setup, and execution safeguards.

### Encoding Reliability

- Improved damaged-source recovery, recovered-output promotion, source timeline handling, stream mapping, and recovery status reporting.

### Diagnostics and Logging

- Improved FFmpeg failure diagnostics and log viewing, including clearer log access, clear-log handling, and Copy All support.

### Documentation

- Modernized the README and refreshed product screenshots.

## [1.5.5] - 2026-09-18

### Encoding Reliability

- Improved recovery for malformed or corrupt source video, including safer handling of repaired inputs before recovered output is promoted.
- Added resilient source-timeline handling and deterministic reconstruction for eligible malformed CFR timestamps.
- Preserved strict validation while making container-aware stream mapping safer for audio, subtitles, attachments, metadata, chapters, and unsupported data streams.
- Improved concurrent encoding-job logging and strengthened recovery-related validation coverage.

### Quality and Stability

- Stabilized deterministic WinForms test hosts and related UI validation workflows.

## [1.5.4] - 2026-09-16

### Duplicate Manager

- Fixed manual Duplicate Manager deletion workflow so unresolved duplicate groups can be selected directly in the grid without requiring prior keeper review. Bulk review now acknowledges groups without manufacturing keeper decisions, while keeper and final-survivor safeguards remain enforced.

## [1.5.3] - 2026-09-16

### Duplicate Manager

- Fixed manual Delete? selections being lost when the Duplicate Manager grid refreshed or rebound. Keeper and protected-row deletion safeguards remain enforced.

## [1.5.2] - 2026-09-15

### Encoding Reliability

- Improved software-decoded media handling when encoding with NVIDIA NVENC.
- Improved compatibility with legacy WMV/ASF and other host-decoded sources.
- Improved recovery from certain malformed or corrupt video packets.
- Improved frame-completeness validation around normal end-of-stream timing boundaries.

## [1.5.1] - 2026-09-15

### Encoding Reliability

- Added conservative recovery for localized malformed CFR source timelines capable of causing large frame loss during otherwise successful FFmpeg encodes.
- Recovery reconstructs the provable presentation timeline using deterministic frame-index timestamps while preserving NVENC and encode intent.
- Fixed a lifecycle issue that could incorrectly report `FinalizationFailed` after recovery, validation, promotion, and final verification had actually succeeded.
- Strict output validation remains enforced.

## [1.5.0] - 2026-09-15

### Encoding Reliability

- Added Intelligent recovery for CFR encodes that complete successfully but produce a material unexplained video-frame deficit.
- Recovery uses software decode and CFR timestamp normalization while retaining NVENC encoding and the original encoding intent, including quality, geometry, container, stream mappings, audio, subtitles, metadata, and restoration settings.
- Recovery is strictly one-shot, and invalid staged output is safely discarded before retry.
- Existing strict output validation remains unchanged; validation tolerances were not weakened.
- Added regression coverage for recovery decisions, command construction, validation, finalization, cancellation, and failure behavior.

## [1.4.3] - 2026-09-13

### Compare Samples

- Fixed Compare Samples failures when seeked samples begin at problematic video decode boundaries on otherwise valid media.
- Added bounded tolerant decode recovery and a small pre-roll retry for eligible sample decode failures.
- Improved Compare Samples diagnostics with sample timestamps, recovery attempts, decode modes, and failure classification.
- Normal production encoding behavior is unchanged.

## [1.4.2] - 2026-09-13

### Encoding Reliability

- Improved target-size accuracy and Auto/manual target handling.
- Target-size jobs now report clearly when source duration is unavailable instead of silently switching to quality-based encoding.
- Improved Auto sizing decisions for already-efficient HEVC sources.
- Improved progress and ETA reliability across recovery retries.

### Queue Analysis

- Added persistent Queue Analysis details to the Encoding Plan view.
- Improved savings/increase wording and recommendation explanations.

## [1.4.1] - 2026-09-12

### Compare Samples

- Fixed side-by-side comparison previews failing for encoded samples with six-channel audio and an unspecified channel layout by normalizing preview audio to stereo before AAC encoding.

### Reliability

- Hardened focused UI test synchronization for hosted Windows runners.

## [1.4.0] - 2026-09-12

### Encoding Intelligence

- Added a structured Encoding Plan experience showing planned video, encoder, resolution, container, audio, subtitle, and target-size decisions.
- Added human-readable decision explanations, source-health and recovery-capability reporting, and preflight, recovery, validation, finalization, and terminal lifecycle outcomes.
- Added hardware-aware historical encoding predictions with expected speed, duration, output size, compression, confidence, and comparable-job counts.
- Historical estimates remain advisory only and never alter encoding behavior.
- Stabilized the Encoding Plan presentation so routine progress, FPS, ETA, elapsed-time, and bitrate updates do not rebuild or clear it.

### Reliability

- Preserved existing recovery, validation, finalization, and staged-output safety behavior.
- Added consistency diagnostics between planned and actual execution outcomes.
- Historical predictions isolate materially different GPU hardware and exclude failed or incomplete jobs from clean-performance cohorts.

## [1.3.14] - 2026-09-11

### AI Benchmark Manager

- Modernized the AI Benchmark Manager with responsive summary cards, structured Details and Comparison inspectors, and an integrated FPS comparison chart.
- Added supplied SVG iconography across benchmark cards, toolbar commands, and analysis headers.
- Fixed summary/grid layout clipping and improved responsive splitter behavior.
- Added remembered AI Benchmark Manager window sizing with safe minimum-size and maximized-state handling.
- Strengthened focused UI regression coverage for layout, icons, comparison semantics, and window-size persistence.

## [1.3.13] - 2026-09-11

### Encoding Reliability

- Added Intelligent recovery for localized source-video corruption that would otherwise abort an encode.
- MediaFlux now retries once with tolerant source-video decoding while preserving the requested encoder, quality, bitrate, mappings, audio, subtitles, and container settings.
- Strict mode continues to fail immediately on source decode corruption.
- Existing output validation and staged finalization remain authoritative, preventing incomplete or invalid recovered outputs from being promoted.
- Improved encode/recovery timing diagnostics and removed validation timing double-counting.

## [1.3.12] - 2026-09-10

### Encoding Reliability & Performance

- Removed an unnecessary full audio-decode preflight that could delay encoding before the actual encoder started.
- Added automatic Intelligent-mode recovery for damaged source audio by safely transcoding only the affected audio stream when possible.
- Preserved strict validation safeguards so incomplete or corrupt outputs are never finalized.
- Improved encode diagnostics and timing telemetry to distinguish source analysis, recovery, encoding, validation, and finalization overhead.

## [1.3.11] - 2026-09-10

### Library Analyzer

- Repaired Visual Duplicates keeper and cleanup workflow with clear Manual Keeper, Suggested Keeper, and Delete Candidate states.
- Restored Review Files to Delete and file-selection-rules review; fixed More Actions commands.
- Strengthened cleanup validation and destructive-operation safeguards; global reviewed cleanup no longer depends on the current page or filter.
- Fixed Library Analyzer navigation so Exact, Visual, and Families remain accessible when no results exist.

## [1.3.10] - 2026-09-10

### Library Analyzer Visual Duplicates

- Repaired the Visual duplicate keeper workflow with explicit manual and suggested keeper presentation.
- Restored the reviewed `Review Files to Delete` workflow with global scope independent of the current page or filter.
- Repaired file-selection-rules review and More Actions command execution.
- Strengthened cleanup eligibility and keeper/candidate revalidation safeguards.

## [1.3.9] - 2026-09-10

### Queue Details and Encoding Diagnostics

- Added a read-only Pre-Encode Encoding Plan showing resolved video, audio, subtitle, restoration, geometry, encoder, and compatibility decisions.
- Added deterministic Encode Failure Analysis with likely failure stage/cause, conservative corrective guidance, bounded FFmpeg evidence, and relevant Encoding Plan context.
- Distinguished user cancellation from actual encode failure without changing encode settings or adding automatic remediation.

### Library Analyzer

- Corrected Library Insights card layout behavior after the Overview dashboard update.

## [1.3.6] - 2026-09-08

### Library Analyzer Overview

- Redesigned the Library Analyzer Overview dashboard with Videos, Library Size, Duplicate Sets, and estimated reclaimable-space KPIs.
- Added Exact, Visual, and Family duplicate/review summaries, library health and enrichment status, storage-by-location visualization, and resolution/codec/container composition.
- Added persisted 30-day library growth history and catalog insights including average bitrate.
- Added direct navigation into Analyzer workflows with responsive, DPI-aware empty/no-history states.
- Added asynchronous DB-only aggregation with safe debounced refresh and lifecycle handling.

## [1.3.5] - 2026-09-08

### Library Analyzer Review & Compare

- Improved duplicate-review action organization, labels, guidance, tooltips, dynamic actions, and responsive layout.
- Eliminated clipping and unnecessary internal action-area scrollbars across supported window sizes and DPI scaling.
- Improved Review & Compare presentation and general Library Analyzer UI stability.

## [1.3.4] - 2026-09-07

### Library Analyzer Duplicate Review

- Clarified duplicate-review workflow with grouped Review, Cleanup, Automation, and Advanced actions.
- Improved labels, guidance, tooltips, dynamic actions, responsive layout, and DPI behavior without internal action scrollbars.
- Corrected Visual Duplicate selection and splitter-persistence test expectations after refresh and layout changes.

## [1.3.3] - 2026-09-07

### Library Analyzer Duplicate Review

- Grouped duplicate-review actions into review, cleanup, automation, and advanced/destructive workflows with clearer labels and responsive layout.
- Added clearer Cleanup Role terminology, contextual guidance, plain-language tooltips, and dynamic protection/ignore action labels.
- Restored Visual Duplicate multi-selection reliably after results refreshes.

## [1.3.2] - 2026-09-07

### Visual Match Relocation

- Either compared video can now be moved directly into the other video's directory while preserving catalog identity and existing analysis/review information.
- Visual Match refreshes the displayed path after relocation.
- Filename collisions are handled safely without silent overwrite, with filesystem/catalog validation and rollback protection.

### Queue Controls

- Fixed responsive Queue Controls layout behavior, preventing circular preferred-height inflation and improving stability during responsive resizing.

## [1.3.1] - 2026-09-07

### Encoding and Update Reliability

- Hardened encoding validation for timestamp/VFR normalization, damaged or truncated sources, A/V and stream integrity, subtitles, hardware/storage failures, and output decode validation.
- Improved diagnostics for corrupt or undecodable media and updater failures.
- Added SQLite-safe pre-update backups that consistently capture committed WAL data without copying live `-wal` or `-shm` sidecars.
- Corrected updater error classification so local database/filesystem failures are not reported as private-repository problems.

> **Upgrade note for v1.3.0 users:** Existing v1.3.0 installations contain the older pre-update backup implementation. If an update reports that `ai-benchmarks.db` is being used by another process, temporarily disable **Automatically backup before updates** and retry, or manually install v1.3.1. Do not delete or recreate the database. After v1.3.1 is installed, automatic updates with pre-update backups enabled work with active idle SQLite-backed services.

## [1.3.0] - 2026-09-07

### Encoding Integrity and Reliability

- Hardened encoding validation for incomplete, corrupt, or unexpectedly altered media while preserving safe recovery behavior.
- Improved timestamp, variable-frame-rate, audio/video, subtitle, hardware, and storage failure diagnostics.
- Added output stream-topology and staged decode-integrity checks to prevent false-success finalization.

## [1.2.0] - 2026-09-05

### Storage Migration Reliability

- Accepted folder-picker-created empty directories as safe migration destinations.
- Rejected destination files, nonempty folders, links, and races without changing the authoritative root.

## [1.1.0] - 2026-09-05

### Configurable Managed Storage

- Added a configurable MediaFlux userdata/storage root with backward-compatible defaults.
- Added safe, verified storage migration with collision, free-space, cancellation, and active-work protection.
- Added Storage & Cache management UI with categorized usage and drive free-space reporting.
- Added safe cleanup of explicitly owned inactive temporary and regenerable data while protecting persistent state.
- Improved AI intermediate and storage lifecycle management to bound abandoned forensic workspaces.

## [0.1.96] - 2026-09-04

- Fixed inaccurate FFmpeg encode progress, ETA, and Current Operation speed reporting.
- Improved authoritative duration handling when FFprobe metadata is incomplete.
- Compacted Encode profile details into Queue Controls.
- Fixed Family Review WinForms lifecycle instability and cascading UI-test failures.
- Fixed a Library Analyzer maintenance/background-work race that could duplicate metadata probing.

## [0.1.95] - 2026-09-03

- Modernized the queue-first Encode workspace with a resizable contextual Details workspace, streamlined Encoding Options, reorganized queue commands/context-menu actions, and a compact Active Encoding Profile.
- Added adaptive current-operation/progress UI with improved layout and state handling.
- Moved restoration controls to the Restoration tab and moved Watch Folder out of Encoding Options while preserving functionality.
- Improved stream-aware duration and frame validation so subtitle timing cannot cause false finalization failures, while retaining truncation safeguards.

## [0.1.94] - 2026-09-03

- Modernized the queue-first Encode workspace with a compact Active Encoding Profile and contextual Details workspace.
- Reorganized queue commands and context-menu actions, improved Encoding Options presentation, and adapted Current Operation/progress display.
- Added cleaner idle status, improved resizing/layout behavior, and persisted UI/grid state handling.

## [0.1.93] - 2026-09-03

### Stream-Aware Encoding Reliability

- Use the authoritative program/video duration for bitrate and size estimation and final validation, avoiding subtitle-driven duration inflation.
- Plan MP4 streams intelligently, including viable ASS/SSA to `mov_text` conversion with stream metadata and forced/default dispositions retained where supported.
- Added persisted Intelligent, Always Ask, and Strict compatibility policies; routine safe MP4 cases no longer show unnecessary prompts.
- Validate mapped video duration and reliable frame counts while continuing to reject genuine truncation, corruption, or meaningful content loss.

## [0.1.92] - 2026-09-02

### AI Restoration Runtime and Diagnostics

- Fixed end-to-end Unicode path handling across FFmpeg, staging, NCNN, validation, and finalization while preserving original filenames.
- Added the AI Runtime Dashboard, shared runtime telemetry, and live performance/health visibility.
- Added the AI Benchmark Manager with comparison, management, and version-validated import/export.
- Added timestamped AI Diagnostics Packages containing runtime, benchmark, hardware, validation, and forensic data.
- Added automatic backend selection with deterministic fallback diagnostics.
- Added host-side TensorRT provider, engine cache validation/rebuild, dynamic-shape profiles, FP16 capability handling, and telemetry/diagnostics integration.
- Added deterministic AI Health evaluation and recommendations, plus benchmark and validation diagnostics improvements.
- TensorRT native hardware execution requires the TensorRT runtime and `mediaflux-tensorrt.exe` bridge to be present before TensorRT becomes an available backend.

## [0.1.91] - 2026-09-02

### AI Diagnostics, Progress, and Benchmark Persistence

- Improved AI restoration process diagnostics, including exact FFmpeg launch snapshots and UTF-8 process output decoding.
- Added richer AI restoration progress reporting with stage, chunk progress, frame counts, FPS, ETA, backend, and runtime configuration.
- Added a persistent SQLite AI benchmark database with automatic cache reuse and invalidation based on driver, backend, model, precision, scale, and GPU changes.
- Expanded regression coverage for Unicode paths, AI progress reporting, benchmarking, and tuning.
- No changes to AI restoration algorithms or restoration quality.

## [0.1.90] - 2026-09-02

### NCNN False-Success Fix

- Detect fatal NCNN/Vulkan failures even when NCNN exits with code 0, preventing black-frame AI output.
- Invalidate legacy tuning cache entries via schema v2 so safe retuning occurs.
- Added regression coverage for false-success backend failures and legacy cache selections.

## [0.1.89] - 2026-09-02

### AI Terminal-Chunk EOF Fix

- Full-source AI restoration now uses authoritative decodable frame counts from `nb_frames`, with an `ffprobe -count_frames` fallback.
- Fixed terminal-chunk EOF/frame-count mismatches without weakening strict frame validation.
- Preserved preview and excerpt frame-count behavior.

## [0.1.88] - 2026-09-02

### AI Restoration Forensic Diagnostics

- Expanded pre-NCNN `ExtractedInput` forensic diagnostics with FFmpeg extraction details, frame-set comparisons, and explicit NCNN-not-invoked reporting.
- Preserved failed AI working directories for investigation and added regression coverage for extracted-input validation failures.
- Preserved AI restoration and validation behavior.

## [0.1.87] - 2026-09-02

### AI Throughput Investigation

- Added diagnostic-only per-chunk timing for extraction, AI restoration, validation, reassembly, startup/shutdown, and FFmpeg process launch latency.
- Added GPU/CPU/VRAM/disk telemetry analysis with effective and theoretical overlapped FPS, stage distribution, busy/idle percentages, pipeline efficiency, and planner-selected versus theoretical chunk sizing.
- Added automatic reporting for GPU starvation, CPU and disk bottlenecks, small-chunk overhead, validation overhead, and process startup overhead.
- Preserved existing AI restoration, planner, benchmarking, provider architecture, diagnostics, UI, quality, and encode behavior.

## [0.1.86] - 2026-09-02

### AI Storage Planner and Diagnostics

- Corrected AI temporary storage estimation to use the peak active working set instead of cumulative video duration.
- Accounted for active extracted frames, restored frames, intermediate video, active working files, and one safety margin.
- Expanded planner diagnostics with peak storage components, safety margin, final required storage, and available storage.
- Updated storage validation and regression coverage while preserving existing AI preview, restoration, planner, benchmark, and encode behavior.

## [0.1.85] - 2026-09-02

### AI Configuration and Provider Experience

- Refined the AI Restoration Advanced Settings UI with independent provider identity, health, and version reporting.
- Added resolved-provider display for Auto backend selection and clearer unavailable-provider messaging.
- Added immediate compatible model/scale refresh and automatic correction of invalid model/scale combinations.
- Preserved existing AI preview, restoration, planner, benchmark, and encode behavior.

## [0.1.84] - 2026-09-01

### AI Provider and Restoration Infrastructure

- Added the versioned, backend-neutral AI Provider SDK and ProviderManager lifecycle/capability negotiation.
- Added immutable provider contracts for identity, capabilities, models, images, requests, results, diagnostics, errors, progress, cancellation, and ownership.
- Added managed native provider bridge scaffolding and the versioned C++ stub provider project implementing the documented ABI.
- Migrated NCNN behind the Provider SDK without changing NCNN inference behavior.
- Added TensorRT runtime, engine, and ONNX model discovery/validation infrastructure; TensorRT inference is not implemented yet.
- Added bounded AI backend benchmarking, resource metrics, comparison, recommendations, and versioned JSON history.
- Improved performance instrumentation and immediate per-chunk diagnostic flushing on cancellation.
- Added AI restoration stability improvements around model resolution, intermediate validation, staged cleanup, and diagnostics.
- Preserved existing planner, previews, recommendations, quality, scheduling, encoding, and NCNN behavior.

## [0.1.83] - 2026-09-01

### AI Restoration Performance Auto-Tuning

- Added automatic performance tuning for the Real-ESRGAN NCNN/Vulkan backend.
- Added optimized NCNN load/process/save thread configuration (`-j`).
- Added automatic tile-size (`-t`) performance tuning.
- Uses a bounded staged benchmark to select the fastest stable configuration.
- Rejects candidates that fail frame, dimension, resource, or existing output validation.
- Caches successful tuning results by GPU, backend, model, AI scale, and resolution class.
- Reuses compatible cached configurations on future AI jobs.
- Corrupt, incompatible, or future-version tuning cache data safely falls back.
- Preserves existing safe NCNN behavior whenever tuning cannot be used.
- Motion previews can reuse compatible cached tuning without expensive repeated benchmarking.
- Added tuning diagnostics including baseline FPS, selected FPS, peak VRAM, and measured improvement.
- No restoration-quality, model, scale, TTA, or output-validation behavior was reduced or changed.

## [0.1.82] - 2026-09-01

### AI Restoration Performance Diagnostics

- Added detailed AI Chunk Planner decision logging showing source resolution, AI scale, estimated frame and temporary storage usage, VRAM and storage limits, selected chunk size, and limiting constraint.
- Added per-chunk performance summaries including extraction, AI inference, validation, reassembly, effective FPS, GPU utilization, GPU VRAM usage, CPU utilization, disk throughput, and temporary storage usage.
- Added AI Planner Calibration Summary to the existing MediaFlux Performance Summary.
- Added measured planner mismatch detection that reports when chunk planning appears overly conservative based on actual hardware utilization.
- Calibration is diagnostic only and does not modify chunk planning or encoding behavior.
- Existing AI restoration, previews, recommendations, scheduling, and output quality remain unchanged.

## [0.1.81] - 2026-09-01

### Updater Improvements

- Optimized the updater backup process by backing up only persistent MediaFlux user data instead of the entire UserData directory.
- Added a persistent backup manifest to distinguish user configuration from temporary runtime artifacts.
- Temporary AI restoration folders, preview caches, staging folders, and other MediaFlux-owned runtime files are now automatically excluded from backups.
- Added safe cleanup of MediaFlux-owned temporary files before backup begins, reclaiming disk space and reducing upgrade time.
- Improved updater progress reporting with clearer status messages during cleanup and backup operations.
- Backup summaries now report temporary files/folders removed, reclaimed disk space, persistent files and folders backed up, and total backup size.
- Missing or optional folders are handled gracefully without interrupting upgrades.
- Existing user settings, restoration profiles, presets, scheduled jobs, Job Manager data, and persistent databases continue to be backed up and restored normally.

## [0.1.80] - 2026-09-01

### AI Restoration Usability

- Added built-in restoration presets for common restoration workflows.
- Added user restoration profiles with save, load, rename, and delete.
- Profiles are stored as versioned JSON documents.
- Added preset/profile selectors within Custom restoration mode.
- Improved restoration workflow by separating built-in presets from user profiles.
- Recommendations never overwrite saved profiles.
- Existing restoration, preview, AI processing, scheduling, and performance behavior remain unchanged.

## [0.1.79] - 2026-09-01

### Performance Instrumentation (Phase 5.1)

Added internal performance diagnostics to aid future optimization.

- Stage timing throughout the encode pipeline.
- AI throughput metrics: total frames, total chunks, average AI FPS, average chunk duration, and fastest/slowest chunk.
- Largest Time Consumers summary showing where encode time is spent.
- Hardware correlation for CPU, GPU, VRAM, RAM, storage, Windows version, FFmpeg version, and AI backend/version.
- AI jobs include lightweight hardware sampling for GPU, CPU, VRAM, and disk throughput.
- Diagnostics are appended to the existing MediaFlux Performance Summary.
- No changes to encoding behavior, AI restoration algorithms, previews, scheduling, or output quality.

## [0.1.78] - 2026-09-01

### AI Final-Resolution Fix

- Fixed AI full encodes incorrectly retaining the AI intermediate/upscaled resolution.
- AI model scale is now correctly treated as an intermediate restoration scale only.
- Final output resolution now follows the configured Restoration/Encode resolution plan.
- \`Original\` output correctly restores the source dimensions after AI processing.
- Explicit final resize remains authoritative and is applied exactly once.
- Final FFmpeg output and output validation now use the same planned dimensions.
- Added diagnostics showing source, AI intermediate, AI scale, planned final resolution, and final scale decision.
- Preview behavior remains unchanged.
- VFR AI support remains unsupported.

## [0.1.77] - 2026-09-01

### AI Batch Processing Optimization

- Major AI restoration performance optimization.
- Replaced per-frame Real-ESRGAN process launches with one directory-mode batch invocation per 180-frame chunk.
- Reduces backend process launches by roughly 180× for full-video AI restoration.
- Five-second AI motion previews use the same batch-processing path.
- Added exact batch output filename/count/dimension validation.
- Preserved live AI progress, monotonic overall progress, and conservative ETA calculation.
- Improved per-chunk diagnostics including elapsed time, effective FPS, model/scale/device, exit/timeout/stderr.
- Improved cancellation and cleanup of partial AI batch outputs.
- Conventional encoding behavior unchanged.
- VFR AI support remains unsupported.

## [0.1.76] - 2026-08-31

### AI Encode-Stage Stabilization

- Added live AI restoration stage/progress reporting during full encodes.
- Added per-frame AI restoration progress and calculated ETA.
- Added visible AI extraction, restoration, reassembly, and validation stages.
- Final FFmpeg encode correctly transitions status back to Encoding.
- Optimized AI operations by resolving backend/model validation once and reusing it throughout processing.
- Conventional encoding, cancellation, and diagnostics remain unchanged.
- VFR AI support remains unsupported.

## [0.1.75] - 2026-08-31

### AI Intermediate Finalization Fixes

- Fixed AI motion-preview and full-encode intermediate finalization.
- Single-chunk AI previews now safely bypass unnecessary concat processing.
- Fixed Matroska staging filename and extension handling.
- Multi-chunk intermediates validate codec, resolution, pixel format, time base, and frame rate before joining.
- Improved FFmpeg diagnostics for AI intermediate failures, including command context, exit status, stderr, and chunk metadata.

## 🎞️ Video Restoration Phase 4B — AI Quality & Reliability

MediaFlux Video Restoration now provides more source-aware AI preview guidance,
stronger reliability safeguards, and safer CFR-only AI processing.

### What's New

- Added temporal stability analysis for AI motion previews
- Added curated AI configuration comparison with bounded session results
- Added AI-aware restoration recommendations and explainable confidence changes
- Improved source picture-condition and compression-artifact analysis
- Added long AI-job temp-space checks, cleanup, cancellation handling, and diagnostics
- Added multi-window source timing characterization and AI eligibility safeguards
- Added CFR-safe AI full encoding plus still and five-second motion previews
- Added live AI restoration stage/progress reporting during full encodes
- Added per-frame AI restoration progress and calculated ETA
- Added visible AI extraction, restoration, reassembly, and validation stages
- Final FFmpeg encode correctly transitions status back to Encoding
- Optimized AI operations by resolving backend/model validation once and reusing it throughout processing
- Fixed AI full encodes incorrectly retaining the AI intermediate/upscaled resolution
- AI model scale is treated as an intermediate restoration scale only; final output follows the configured resolution plan
- \`Original\` output restores source dimensions after AI processing, while explicit final resize remains authoritative exactly once
- Final FFmpeg output and validation use the same planned dimensions, with diagnostics for source/intermediate/final resolution decisions
- Replaced per-frame Real-ESRGAN process launches with one directory-mode batch invocation per 180-frame chunk
- Reduced backend process launches by roughly 180× for full-video AI restoration
- Five-second AI motion previews use the same batch-processing path
- Added exact batch output filename/count/dimension validation
- Preserved live AI progress, monotonic overall progress, and conservative ETA calculation
- Improved per-chunk diagnostics, cancellation, and cleanup of partial AI batch outputs
- Preserved original audio, subtitles, metadata, chapters, and ancillary streams through split-source encoding
- Added saved-job and scheduled-job support for AI restoration through the shared encode path

### Safety / Behavior

- Conventional restoration and AI Off remain fully supported
- AI restoration remains opt-in and never silently falls back to non-AI processing
- AI restoration currently requires verified CFR video
- VFR, irregular, or unverifiable timing is safely rejected for AI restoration while conventional restoration and normal encoding remain available
- Explicit restoration settings remain user-controlled; analysis and recommendations never silently enable AI

### Current Limitations

- VFR AI restoration is not supported; no VFR capability is exposed in the application
- Temporal analysis is bounded and heuristic rather than a temporal ML model
- AI restoration requires a locally available, validated backend/model/device

### AI Model Resolution Fixes

- Fixed Real-ESRGAN NCNN discovery for scale-specific `realesr-animevideov3-x2`, `-x3`, and `-x4` model files
- `realesr-animevideov3` now resolves automatically to the correct scale-specific backend model
- Fixed already-suffixed model handling so duplicated names such as `-x2-x2` cannot occur
- Complete matching `.bin` and `.param` pairs are required before a model is offered
- Correctly validates `realesrgan-x4plus` and `realesrgan-x4plus-anime` compatibility and supported scale
- Preview, validation, and full encode share the same resolved backend model
- Advanced Settings now provides detected compatible model selection and clearer unavailable-state validation

## 🤖 Video Restoration Phase 4A — AI Restoration

MediaFlux now includes optional GPU-accelerated AI restoration for low-resolution and degraded video, with particular support for vintage animation.

### What's New

- Added optional NCNN/Vulkan AI restoration with Animation and General model modes
- Added backend, model, Vulkan device, scale, and capability validation
- Added AI scale controls independent of final output resolution
- Added bounded deterministic frame processing and validated FFV1/MKV intermediates
- Added AI still-frame and five-second motion preview processing
- Added split-source encoding support so AI video can retain original ancillary streams

### Safety and Reliability

- AI restoration remains Off by default and never silently falls back to conventional encoding
- Pre-AI, AI, post-AI, and final scaling stages are centrally planned
- Frame sets, timing, resolution, intermediate files, and final previews are validated before promotion
- Temporary AI artifacts are cleaned after processing, failure, or cancellation
- VFR or ambiguous timing sources are rejected rather than guessed

### Current Limitations

- AI intermediate processing currently requires a sufficiently deterministic constant frame rate
- No Python runtime, automatic model downloads, VapourSynth, or temporal/interpolation models are included

## 🎞️ Video Restoration Phase 3

MediaFlux Video Restoration now includes a dedicated visual comparison workflow,
making it possible to inspect restoration results before committing to a full encode.

### ✨ What's New

- Added **Preview Restoration...** to Video Restoration controls
- Added dedicated **Original | Restored** comparison window
- Added Side-by-Side, Original-only, and Restored-only viewing modes
- Added representative sample navigation across the source
- Added random sample selection
- Added synchronized timestamp-based Original/Restored comparisons
- Added five-second motion previews for evaluating restoration during playback
- Added restoration-analysis information directly to the preview workflow
- Added full-duration video timeline/scrubber with clickable and keyboard-adjustable seeking
- Added current/total timestamp display and debounced preview refresh during scrubbing

### 🔍 Restoration Comparison

Users can now preview:

- Restoration Off
- Current restoration settings
- Analyze / Recommend result

Recommended restoration can be previewed without changing the actual encode configuration.

**Apply to Encode Settings** is the explicit action that transfers previewed settings to the
encode configuration.

### 🧠 Analyze / Recommend Integration

- Existing Phase 2 analysis results are shown in the preview
- Analyze / Recommend can be run directly from the preview workflow
- Recommendations can be visually evaluated before being applied
- Restoration remains fully user-controlled

### 🎬 Preview Accuracy

- Original and Restored frames use the same source timestamp
- Restored previews use the central MediaFlux restoration pipeline
- Preview uses the same restoration filter ordering and capability validation as normal encoding
- Restoration resizing and normal encode scaling follow the same effective ordering as the real encoder
- Resolution changes are clearly indicated
- Effective preview filter chains are logged for diagnostics

### ⚡ Performance & Caching

- Still and motion previews are cached to avoid unnecessary FFmpeg regeneration
- Original frames can be reused when only restoration settings change
- Identical preview requests reuse cached results
- Preview cache is bounded to prevent uncontrolled temporary-file growth
- Existing FFmpeg capability inventory is reused

### 🛡️ Safety & Behavior

- Previewing restoration does not silently alter encode settings
- Analyze / Recommend does not automatically enable restoration
- Only **Apply to Encode Settings** changes the active restoration configuration
- Preview generation supports cancellation
- Temporary preview data is managed automatically
- Restoration capability validation remains centralized

### 📌 Current Limitations

- Interactive wipe/divider comparison is not included yet
- Motion comparison uses MediaFlux's existing external-player workflow
- AI restoration/upscaling and VapourSynth are not included yet

### 🛠️ Preview Reliability & Stability

- Added request identities and cancellation gating so stale asynchronous previews cannot replace newer selections
- Reorganized preview controls into Navigation, Restoration Preview, Analysis, and Actions groups
- Replaced ambiguous preview actions with an explicit No Restoration / Current Settings / Recommended selector
- Added concise ready, analyzing, generating, cached, canceled, and failure status feedback
- Added still-image validation before cache reuse and bounded cleanup of stale staging files
- Fixed motion preview generation to use unique staging files, await FFmpeg completion, validate output size and video duration with FFprobe, and atomically promote only valid clips
- Fixed invalid, truncated, canceled, or failed motion previews being exposed to the external player or reused from cache
- Serialized generation per cache artifact to prevent concurrent operations from competing over the same output path

### 🔧 Additional Fixes / Improvements

- Added bounded, cache-aware preview generation without changing the normal encoding behavior.

### 🎞️ Introducing Video Restoration

MediaFlux now includes the foundation of a new Video Restoration system designed
to improve older, lower-quality, and archival video during encoding—particularly
vintage animation, DVD sources, VHS/TV captures, and similar material.

Phase 1 introduces:

- Video Restoration integration with the normal encoding pipeline
- Vintage Animation – Light and Vintage Animation – Restore presets
- DVD Animation Restore and VHS / TV Capture Restore presets
- Custom restoration controls for denoise, artifact cleanup, debanding, sharpening,
  deinterlace, color adjustment, and optional aspect-preserving resize
- Restoration support for saved jobs and scheduled encoding
- Restoration logging and validation

## 🎞️ Video Restoration Phase 2

MediaFlux Video Restoration is now more intelligent, source-aware, and safer when evaluating restoration capabilities.

### What's New

- Added Analyze / Recommend for Video Restoration
- Added bounded source sampling for picture-condition analysis
- Added conservative Noise and Banding classification
- Added restoration recommendations with clear explanations
- Animation Encode Hint now contributes to restoration recommendations
- Added FFmpeg restoration filter capability detection
- Added safer restoration preflight validation before encoding

### Improvements

- Restoration recommendations now account for detected source characteristics
- Compare uses the same restoration configuration and validation path as normal encoding
- Normal, scheduled, and saved-job encoding now validate required FFmpeg restoration filters before launching FFmpeg
- FFmpeg capability results are cached to avoid unnecessary repeated checks
- Update window now presents richer, more readable release notes

### Fixes

- Fixed FFmpeg restoration capability detection incorrectly reporting built-in filters as unavailable
- Corrected parsing of real FFmpeg `-filters` output, including flags such as `TS` and `T.`
- Fixed empty/malformed filter inventories being cached as authoritative
- Prevented inventory failures from being misreported as missing restoration filters
- Confirmed parser support for hqdn3d, deblock, deband, and unsharp

### Safety / Behavior

- Restoration remains opt-in and is never automatically enabled
- Explicit user restoration settings always take precedence
- Uncertain analysis results are reported as Unknown rather than guessed
- Telecine/IVTC decisions remain conservative and are not automatically forced
- Known-missing filters fail cleanly before FFmpeg is launched
- Failed or uncertain capability detection is reported as `Unknown`, not falsely as unavailable

### Current Limitations

- Blocking detection remains conservative; MPEG-2 SD material may infer Moderate blocking while other uncertain cases remain Unknown
- Noise/banding analysis uses lightweight FFmpeg signal statistics rather than dedicated artifact-detection models
- AI restoration, VapourSynth, and Original-vs-Restored preview comparison are not included yet

Restoration remains disabled by default, so existing encoding behavior is unchanged
unless explicitly enabled. This is the foundation for future MediaFlux restoration
capabilities.

### Safer Encoding

- Added transactional encoding: output is written to a staged file, validated with
  FFprobe and representative decode checks, promoted without overwrite, and verified
  again before it is considered successful.
- Source deletion now fails closed until encode success, staged validation, promotion,
  and final verification all complete. It also rechecks the final output identity and
  retains the source after cancellation, validation failure, or output change.
- Added MP4, Matroska (MKV), and per-file Auto container selection. Auto keeps selected
  streams safely and explains the resolved container; container choice cannot bypass
  finalization safeguards.
- Retained provider-based NVENC, QSV, libx264, libx265, and SVT-AV1 selection with
  stable IDs, capability validation, calibrated targeting, and Smart Encode guidance.

### Smarter Storage Optimization

- Added built-in and custom Library Policy Profiles with explainable compliance,
  confidence, projected savings, and conservative unsupported/review outcomes.
- Added advisory Storage Reclamation planning across exact duplicates, reviewed visual
  matches/families, and policy re-encode opportunities, with physical-copy
  deduplication and explicit **Projected reclaim**, **Ready reclaim**, and
  **Actually reclaimed** accounting.
- Added runtime confidence, historical throughput, savings-per-compute-hour estimates,
  and compute-aware ordering without overstating synthetic prediction accuracy.
- Cleanup continues through the established revalidation/confirmation services;
  re-encode opportunities are revalidated and handed to the normal queue without
  starting encoding or changing global settings.

### Library Health & Integrity

- Expanded the SQLite Library Analyzer through schema 12 with scalable exact and
  visual duplicate families, persistent keeper/Not Match/protection decisions,
  recovery evidence, and bounded database paging.
- Added non-destructive Quick Scrub and explicit Full Scrub, source-fact-bound results,
  bounded retry queues, stale-result detection, and unavailable-location safety.
- Full Scrub remains manual and is never selected by scheduled maintenance.

### Automation

- Added disabled-by-default per-location Scheduled Maintenance with explicit windows,
  missed-run policy, manual Run Now, bounded history, changed-file targeting, and
  safe cancellation/restart behavior.
- Maintenance coordinates existing scan, metadata, duplicate, visual, and targeted
  Quick Scrub services. Encoding has priority; maintenance cannot approve/delete
  media, enqueue/start encodes, or schedule Full Scrub.

### Diagnostics & Performance

- Added a live Diagnostics tab and persistent bounded summaries for FFmpeg speed, FPS,
  bitrate, elapsed/ETA, encoder/preset, concurrency, CPU/memory signals, finalization
  overhead, and maintenance overlap.
- Unsupported GPU-engine, VRAM, and exact storage-wait counters are reported as
  unavailable. Diagnostic observations are deterministic and never alter encoder
  behavior or settings.

### Reliability / Scalability

- Preserved bounded scan/enrichment queues, 200-row catalog UI pages, indexed visual
  candidate generation, bounded policy/reclamation inputs, and 300-sample diagnostic
  retention for large libraries.
- Added sequential migration/restart coverage for every supported catalog schema,
  backward-compatible JSON/statistics loading, complete application-data backup
  coverage, and cancellation/disposal hardening.
- Corrected stale architecture and README descriptions so implemented catalog,
  optimization, integrity, maintenance, and diagnostics layers are documented as
  current functionality.

## [0.1.3] - 2026-07-18

### Fixed

- Automatic target-size calculation now uses improved media metadata and
  produces more accurate queue estimates.

## [0.1.2] - 2026-07-18

### Changed

- Expanded the README with additional MediaFlux screenshots.

## [0.1.1] - 2026-07-18

### Added

- GitHub Releases-based application updates with an in-app update prompt.
- Automated Windows release packaging through GitHub Actions.
- Release documentation for maintainers.
- Dedicated application-data paths for durable settings, history, logs, and
  other user data.

### Changed

- Replaced the network-folder, timestamp-based updater with versioned GitHub
  releases.
- Improved backup handling and migration of existing user data.

## [0.1.0] - 2026-07-18

### Added

- Initial MediaFlux release, established as an independent project from
  GoEncode.
- Batch media encoding with CPU and GPU codec support, presets, progress
  reporting, and target-size estimates.
- Duplicate-media analysis and configurable keeper scoring.
- Folder imports, watch folders, Explorer integration, audio tools, history,
  backups, and configurable application settings.

[Unreleased]: https://github.com/SuperBee516/MediaFlux/compare/v1.7.3...HEAD
[1.7.3]: https://github.com/SuperBee516/MediaFlux/compare/v1.7.2...v1.7.3
[1.7.2]: https://github.com/SuperBee516/MediaFlux/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/SuperBee516/MediaFlux/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/SuperBee516/MediaFlux/compare/v1.6.4...v1.7.0
[1.6.4]: https://github.com/SuperBee516/MediaFlux/compare/v1.6.3...v1.6.4
[1.6.3]: https://github.com/SuperBee516/MediaFlux/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/SuperBee516/MediaFlux/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/SuperBee516/MediaFlux/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/SuperBee516/MediaFlux/compare/v1.5.10...v1.6.0
[0.1.3]: https://github.com/SuperBee516/MediaFlux/releases/tag/v0.1.3
[0.1.2]: https://github.com/SuperBee516/MediaFlux/releases/tag/v0.1.2
[0.1.1]: https://github.com/SuperBee516/MediaFlux/releases/tag/v0.1.1
[0.1.0]: https://github.com/SuperBee516/MediaFlux/releases/tag/v0.1.0
