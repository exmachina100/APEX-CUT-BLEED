# Bloodshot integration gate

Pinned upstream: anomalyco/bloodshot@c069a6e1f83fccc6dd977fb33c9e1021c00d46cf (MIT, early 0.1.0).
Compiler: 0.0.23; upstream packages: f3fc22cb0beab5bef698feaf274a7d472deb61af.

Windows is experimental, requires LLVM 19+, MSVC x64 SDK, and upstream staged FFmpeg 8.1.3, wgpu-native 29.0.1.1 and zlib 1.3.2. Run upstream setup in its own checkout. Do not vendor random package versions. Do not redistribute GPL-linked binaries without license review.

## Adapter boundary
The application timeline is canonical. The initial adapter is a local process behind a typed media service, with executable path and working directory explicitly configured, argument arrays rather than shell interpolation, local media paths only, bounded timeouts and cancellation. No credentials are passed. The preview protocol is JSONL; one in-flight request per process initially. Serialize source-in, timeline start and duration in exact frames. Track stable clip IDs and revisions; reject stale responses. Unsupported operations fail explicitly rather than being dropped. Never mutate the canonical project on render failure.

Gate M0: pinned upstream setup, CPU verify copper_relay, CLEAN result. This proves upstream runtime only.
Gate M1: render a local synthetic movie, inspect decoded frame count, dimensions, codec and audio.
Gate M2: initialize a project from the movie, seek forward/backward using JSONL, compare frame hashes at repeated seeks.
Gate M3: apply a reversible edit, validate output duration and revision, render and independently decode.
Gate M4: connect studio media import, preview and export to adapter; keep undo/redo and timeline source authoritative.
Gate M5: real Windows GPU playback, performance, color and audio sync; original parity scenarios.

Known upstream Windows gaps: no frames CLI (use review); native live-take playback is not verified; full GPU behavior not established on hosted runners. The first CI job runs only M0, not the studio integration.

References: https://github.com/anomalyco/bloodshot/blob/c069a6e1f83fccc6dd977fb33c9e1021c00d46cf/docs/setup.md and docs/editing.md in that revision.
