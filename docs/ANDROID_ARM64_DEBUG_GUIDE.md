# Android ARM64 Chromium Build & Blink Source-Level Debugging Playbook

Reference diagnostic workflow for reproducing and isolating `CanvasRenderingContext2D` / `Skia` and `WebAudio` (`OfflineAudioContext`) API consistency defects on **Android ARM64** versus a stock baseline Chromium build.

## 1. Baseline & Custom Build Configuration (`args.gn`)

```gn
target_os = "android"
target_cpu = "arm64"
is_debug = false
symbol_level = 1
dcheck_always_on = true
is_component_build = false
enable_nacl = false
blink_symbol_level = 1
v8_symbol_level = 1
```

Build & install APK onto ARM64 test device:
```bash
gn gen out/AndroidArm64
autoninja -C out/AndroidArm64 chrome_public_apk
out/AndroidArm64/bin/chrome_public_apk install
```

## 2. Isolating Why Diagnostics Report "Spoofed" or "Fingerprinting Resistance"

| Symptom in Diagnostic Suite | Exact Chromium / Blink C++ Location to Inspect | Verification Signal |
|---|---|---|
| Canvas flagged even when custom control is **OFF** | `third_party/blink/renderer/core/canvas_interventions/` or `RuntimeEnabledFeatures::FingerprintingCanvasImageDataNoiseEnabled` or unpropagated `blink::mojom::WebPreferences` IPC (`RenderViewImpl` -> `WebSettingsImpl`) | `TRACE_EVENT` in `BaseRenderingContext2D::getImageDataInternal` & `HTMLCanvasElement::ToDataURLInternal` |
| `toDataURL` != `getImageData` or Worker mismatch | Divergent hooks between `html_canvas_element.cc`, `base_rendering_context_2d.cc`, and `offscreen_canvas.cc` (`WorkerGlobalScope` lacks `LocalDOMWindow`) | Invariant #4 & #5 in `diagnostics/consistency_probe.html` |
| Premultiplied-alpha / Solid-fill impossible pixel flag | Perturbing `SkPixmap` where `alpha == 0` (`R/G/B > 0`) or modifying interior non-AA pixels of integer `fillRect` | Invariant #1 & #2 (`nonZeroBytes > 0` or `deviantPixels > 0`) |
| `AudioContext` flagged as "Spoofed" | In-place mutation inside `AudioBuffer::getChannelData()` (`audio_buffer.cc`) advancing on each read, desynchronizing `copyFromChannel()` & `RealtimeAnalyser`, or injecting noise into zero-gain silent buffers | Invariant #6, #7, #8 (`read1 != read2` or `chan != copy`) |

## 3. Native Debugging & Tracing on Android ARM64

1. **Perfetto / Chromium Trace Capture (`blink,canvas,webaudio`):**
   ```bash
   build/android/adb_profile_chrome --browser=build \
     --trace-categories="blink,canvas,webaudio,gpu" --time=10
   ```
2. **Symbolicated Renderer Crash / Stack Inspection & LLDB Attach:**
   ```bash
   out/AndroidArm64/bin/ chrome_public_apk gdb --sandboxed-renderer
   # Or attach LLDB directly to renderer PID:
   third_party/android_ndk/toolchains/llvm/prebuilt/linux-x86_64/bin/lldb
   ```
3. **Blink Unit & Web Tests Regression Validation:**
   ```bash
   autoninja -C out/AndroidArm64 blink_unittests blink_platform_unittests
   out/AndroidArm64/bin/run_blink_unittests --gtest_filter="*Canvas*:*AudioBuffer*"
   ```
