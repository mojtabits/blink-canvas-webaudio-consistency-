# Chromium / Blink C++ Canvas2D & WebAudio Surface Consistency Reference

Sanitized source-level Chromium/Blink C++ reference patch, 8-invariant browser diagnostic harness, and Android ARM64 debugging playbook addressing `"Spoofed"` / `"Fingerprinting Resistance"` diagnostic flags in custom Chromium builds.

![Baseline Chromium 8-Invariant Consistency Probe](docs/blink_consistency_probe.png)

## Repository Contents

1. **[`patches/0001-blink-canvas2d-webaudio-consistency.patch`](patches/0001-blink-canvas2d-webaudio-consistency.patch)**
   - **WebPreferences -> Blink Settings Gating:** Prevents residual intervention paths (`CanvasInterventions` / custom switches) from firing when configurable per-profile controls are disabled.
   - **Single-Boundary `CanvasSnapshotCanonicalizer` (`SkPixmap`):** Unifies `HTMLCanvasElement::ToDataURLInternal`, `BaseRenderingContext2D::getImageDataInternal`, and `OffscreenCanvas` readbacks while strictly preserving Skia `kPremul_SkAlphaType` invariants (`RGB <= A`, untouched `alpha == 0` & uniform solid fills) and read idempotency.
   - **Post-Render `OfflineAudioDestinationHandler::NotifyComplete` Boundary:** Eliminates non-idempotent in-place `AudioBuffer::getChannelData()` mutation so `getChannelData(0)` repeated reads and `copyFromChannel()` remain bit-identical while keeping zero-gain silent buffers strictly `0.0f`.

2. **[`diagnostics/consistency_probe.html`](diagnostics/consistency_probe.html)**
   - Self-contained diagnostic suite testing the **8 deterministic HTML5 Canvas 2D, Skia premul, Worker `OffscreenCanvas`, and `OfflineAudioContext` spec invariants** used by modern fingerprinting & consistency test suites to detect broken hooks.

3. **[`docs/ANDROID_ARM64_DEBUG_GUIDE.md`](docs/ANDROID_ARM64_DEBUG_GUIDE.md)**
   - `gn` / `autoninja` (`target_os="android"`, `target_cpu="arm64"`), Perfetto `TRACE_EVENT` (`blink,canvas,webaudio`), LLDB renderer attach, and `blink_unittests` verification steps.
