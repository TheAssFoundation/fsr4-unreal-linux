# Session — 2026-12-25 — Automatic driver patcher (ue-radv-patch)

- **Done:** `DriverPatches/mesa-radv-r64-sampled/autopatch/`, installed and enabled for this user. Unreal (through `ue-project`) now uses Mesa 26.3.3 + the patch (`51cf647c46cd5a60`); the earlier 27.0-devel build is `previous`.
- **Tested in a private copy:** patch no longer applies (one AssCode job, into a throwaway queue), a bad and a good repaired patch, accept, rollback, damaged driver, no internet; live: build, trigger on a changed folder, `ue-project` dry run and its fallback.
- **Bug found by those tests and fixed:** the 64-bit check ignored its own exit code (pipefail plus `|| true` reset PIPESTATUS), so an unpatched driver was accepted. It now needs a printed PASS.
- **Not tested:** Unreal itself on the new driver, a real AI repair, the trigger from a real pacman run.
- **Next:** owner starts a project with `ue-project` and checks FSR 4 ML frame generation; `ue-radv-patch rollback` if anything is off.

# Session — 2026-12-11 (later) — Release v4.2.0-linux

- **Build stage:** plugin `4.2.0-linux` (Version 5) packaged with `Native/package-plugin.sh`: `artifacts/FSR-4.2.0-linux-UE5.6.1-Linux-x86_64.zip`, SHA-256 751d5bb4…075e, 294 files, integrity OK, SDK checksums OK, frame generation DLL and module present. Not run from an extracted copy (another session's editor held the single-editor slot); the runtime libraries are byte-identical to production.
- **Fixed for the release:** `FilterPluginLinux.ini` did not list `amd_fidelityfx_framegeneration_vk.dll`, so a plugin package lacked frame generation (game packaging already staged it via Build.cs). Plugin README updated (frame generation, links to engine/driver patches; it pointed at a nonexistent `EnginePatches/` inside the plugin).
- **Upstream report drafts** for Mesa, Epic (5 + 1 optional) and ffx-vk-linux: `~/Documents/Upstream Bug Reports/` (outside the repo, not submitted).

# Session — 2026-12-11 — Repository brought up to the production state

- **Build stage:** the repository's plugin tree is byte-identical to the plugin in production (the user's UE 5.6.1 game), including the frame generation module and `amd_fidelityfx_framegeneration_vk.dll` (hash matches `SDK-SHA256SUMS`). The bridge patch equals the `linux-frame-generation` fork head. Nothing was rebuilt.
- **Published:** frame generation (both models), the five engine patches that were only local (swapchain image count, RT geometry swap, streamable asset push race, RigLogic reader race, PSO precaching in editor), the RADV r64 sampled image patch (`DriverPatches/`), the secondary-state repro test source.
- **README:** current state; frame generation section (modes, startup, status, how it works, tests, limits); native Wayland and HDR10 (SDL dynamic API hand-over to sdl2-compat for the xdg_positioner crash, KDE virtual keyboard must be off, HDR10 only on native Wayland, how UE 5.6.1 is switched to PQ, VSync on Wayland); engine fix table; driver fix. Changelog and third-party notices updated.
- **Found while writing:** Automatic frame generation picks ML on any RDNA 4 device and does not detect the RADV fix, so on stock Mesa modes 1 and 4 crash the driver; documented (use mode 3). A capability check is a possible plugin fix.
- **Next:** new release archive with frame generation (the published `v4.1.2-linux` predates it); HUD-less input for frame generation; packaged-build frame generation test.

# Session — 2026-12-04 — Linux viewport policy candidate

- **December 5 follow-up:** ASSMAN's matched 2° sweeps found no stale 20° span in the HDR game render target or in the offscreen level editor's Slate output, including right-button mouse-look and a hardware-RT repeat. The receipt paths and coverage are in `VULKAN_RENDERING.md`. Desktop scanout and the reported stale-view call remain unverified.
- **Cooked hardware-RT follow-up:** Two cooked City runs crashed during Vulkan acceleration-structure retirement. The symbolized stack points to `FVulkanRayTracingGeometry::ReleaseBindlessHandles()` from a null-device deletion proxy created by `FVulkanDynamicRHI::RHIReplaceResources`. The private repair transfers the handle, buffer and owning descriptors with a valid device. The relinked City round trip passed with hardware RT and FSR 4.1.2. The private `CookedRTRepair.rWcR0f/UE-5.6.1-Vulkan-RT-streamout.patch` passed a no-fuzz dry run against the installed 5.6.1 source.

- **Build stage:** Built the `4.1.2-unified.3` Linux plugin ZIP and checked its integrity. Independent extraction in standalone `-game` and the relinked cooked fixture each passed all five provider requests with and without FP8. Archive: `artifacts/FSR-4.1.2-unified.3-UE5.6.1-Linux-x86_64.zip`; standalone receipts: `artifacts/ExtractedUnified3.rir2KY/`.
- **Viewport policy:** Ordinary level and material preview views stayed outside FSR by default. Experimental level FSR and mixed material preview rendering worked. Big City passed three PIE cycles per run in SDR offscreen and private Wayland, covering selected and new-window PIE, explicit 4.1.2/3.1.6 and Automatic. View states and first dispatch resets were distinct. The logged editor poses matched submitted views; image freshness and the reported rubberbanding cause are unresolved.
- **Regression and performance:** Repeated validation-off three-way City benchmark could not isolate a cost because of between-block drift. The supplemental FSR-disabled native-secondary fixture passed readback on both stock and patched, so the matched City corruption and validation results remain the differentiating repro. Updated `VULKAN_RENDERING.md` and the local Epic draft.
- **Editor images:** At 16 matched poses after warming Big City, FSR readbacks each best matched the corresponding TSR and TAAU pose. The stepped readback did not reproduce the continuous-navigation symptom.
- **Hardware Lumen and editor cadence:** The expanded Big City GPU profile confirms hardware screen-probe and reflection dispatches. Six warmed continuous editor pans had zero backward camera steps and overlapping native/FSR Wayland buffer-submission cadence. Compositor image ordering and the user's desktop symptom remain unresolved. Evidence: `Saved/FactionRebuild/FSRViewportPolicy_hdr_rt.X4DstJ` in the ASSMAN project.
- **Four-pane and asset previews:** Two perspective level view states stayed native by default and used FSR only with the experimental flag. Both coexisted with native skeletal mesh and animation previews (`Saved/FactionRebuild/FSRPreviewViews.2AvbFg`).
- **Next:** Complete compositor-side observation and live Mutable streaming before production rollout.

# Earlier session — 2026-12-04 — Vulkan secondary command state

- **Build stage:** UE 5.6.1 VulkanRHI rebuilt in an isolated engine tree. The bundled source patch invalidates cached primary graphics state after `vkCmdExecuteCommands`; the stock engine install remains the comparison baseline. Plugin version `4.1.2-unified.2` includes the patch and changelog.
- **Verified:** The stock City Sample fixture went from 99.66% bad RGB samples to 0% with both exact providers. Modern validation no longer reports viewport/scissor VUIDs `07831`/`07832` with 3.1.6. `r.ParallelShadows=0` alone did not repair the stock scene or the two failing HDR10 Big City angles. The patch passed all eight City angles with VSM and parallel RDG/RHI. [`VULKAN_RENDERING.md`](VULKAN_RENDERING.md) records the method, samples and upstream comparisons.
- **Cooked:** Rebuilt and relinked `FsrVulkanTest` against the patched RHI, then ran its cooked content with both GPU feature configurations. All five provider transitions matched in each run, including explicit ML rejection and Automatic compute selection without FP8. Evidence: `artifacts/cooked-vulkan-rhi.uEktUd/`.
- **Additional coverage:** Source-patched stock tests passed translucent tint, modulation, half-resolution depth-based translucency, DOF/post-process material, spawn, mesh replacement, despawn, reset on camera cut, and moving-camera dispatch. The 1080p HDR benchmark records wall and GPU percentiles, RSS and per-process VRAM. Background cook load and residence drift limit performance comparisons.
- **Next:** Finish the Linux plugin archive, full patched provider matrix, and live gameplay checks before production rollout.

# Session — 2026-11-28

## Unified FSR upscaling

- Version `4.1.2-unified.1` selects FSR 4.1.2 or an enumerated 3.1 compute
  provider before context creation. Explicit modes never substitute another
  provider. The selected SDK ID is pinned and verified, and gameplay code
  can read the active dispatch through the runtime Blueprint/C++ library.
- The project built in UE 5.6.1 Linux. The on-device provider exercise verified
  Automatic → Compute → ML → Disabled → Automatic on the RX 9070 XT. With
  `DISABLE_UE_FSR4_VULKAN_LAYER=1`, Automatic used 3.1.6 and the explicit ML
  request reported unsupported device features while Unreal kept rendering.
  Both runs checked the published runtime CVars and captured the test scene.
- Linux `BuildPlugin` succeeded, and the resulting
  `artifacts/FSR-4.1.2-unified.1-UE5.6.1-Linux-x86_64.zip` passed both provider
  sequences from an independent extraction. Removing the layer manifest
  from a test extraction produced an initialization diagnostic with no
  provider swap. The archive contains no Win64 runtime files.
- Each provider separately exercised all five quality modes, a camera cut,
  reactive masks enabled, sharpened output and a 1600×900 capture. At 720p
  Quality, warm dispatch samples were 0.31 ms (ML) and 0.18 ms (compute).
  The stock Linux Vulkan RHI does not support engine-controlled dynamic
  resolution, so that feature could not be runtime-tested locally.
- Windows D3D12 and Vulkan use separate native signed SDK staging; Linux does
  not link or stage the Win64 DirectX libraries. The installed UBT explicitly
  rejected Win64 before compilation. Windows Vulkan is compute-only; no Win64
  or additional GPU runtime coverage is claimed. Rider MCP was attached to a
  separate project and did not provide diagnostics for this checkout.
- Next: build/test on Windows UE 5.6.1 with its native SDK and validate other GPUs.

## Normal launch and runtime toggling

- Both Scorched Mars crash reports stopped in `FFXVulkanBackend::Init()` at the fatal FP8 feature check, called by `FFXFSRTemporalUpscaler::Initialize()` and `FFXFSRViewExtension::SetupViewFamily()`. One draw was in PIE and the other was in the editor viewport. The failing sessions launched without the Vulkan layer, and the PIE crash still occurred with `r.FidelityFX.FI.Enabled=0`. No FSR context had been created.
- The installed plugin now makes the bundled implicit layer discoverable in its `PostConfigInit` module. It gates activation on the current Unreal project and restores the process environment after engine initialization. No external layer installation or UE source changes are needed. A `vkcube` run outside Unreal did not discover the layer; when deliberately given the discovery environment, it loaded the layer but received unchanged device settings.
- Missing or inactive layer/FP8 support rejects the request in the Output Log, restores `r.FidelityFX.FSR.Enabled=0`, and creates no FSR context. The exact-provider checks remain in place. Removed Linux frame-generation and D3D12 settings, CVars, and stale configuration import.
- The enable callback now preserves the pre-FSR screen percentage across repeated assignments. A disable invalidates history in render-command order; contexts stay alive until their GPU fences complete. Reactivation resets history even if off and on are issued before the next draw.
- Rebuilt Scorched Mars, the release ZIP, and the packaged test game. A desktop-launched Scorched Mars editor and a Rider-launched editor passed viewport and PIE toggle tests with Fab disabled for the tests. The regular Rider configuration enabled FP8 but hit a separate startup crash in `FFabBrowser::OpenTab` → `CefInitialize`, confirmed from the core. The direct packaged ELF drew successfully with provider `f5a5ca1e01001002`; it also exited normally after FSR explicitly rejected a missing manifest. Separate automated editor quits can still hit the baseline Slate/ICU shutdown fault after all FSR contexts have been destroyed.

## Public distribution and local install

- Updated the GitHub README with a short install guide, the tested hardware and software, and direct links to AMD's and the bridge's licenses. The README describes the project as an unofficial community port.
- Prepared `fsr-gjtbub/source/` as a clean GitHub source copy and placed the prebuilt plugin ZIP beside it for a GitHub Release.
- Verified all three signed Vulkan DLLs against AMD's tagged v2.4.0 license and checked the separate MIT license from the official `FSR-560` Unreal download. The source distribution and release ZIP include only the required signed loader and upscaler. Both match AMD's original files byte-for-byte.
- Added the official SDK license and upstream third-party notice, the bridge notice, and a SHA-256 manifest to the plugin. Added an allowlist for runtime packaging. `Native/prepare.sh` now works with the in-tree DLLs; all three upstream bridge tests and the validated standalone readback passed.
- Release asset: `artifacts/FSR-4.1.2-UE5.6.1-Linux-x86_64.zip`. Verified the ZIP's contents and original DLL bytes; the cooked test game also rendered and exited cleanly using the newly staged launcher and notices. The prebuilt bridge is linked against CachyOS system libraries; other distributions may need a local native-runtime build.
- UnrealBuildTool rejected an entire repository copy under `Engine/Plugins` because `Build` and `build` collide under its case-insensitive directory enumeration. Generated outputs now go to `artifacts/`. Moved the misplaced copy intact to `~/projects/fsr4-unreal-linux-engine-copy` and installed only the packaged `FSR` folder in Scorched Mars.

## Build stage

Working **FSR 4.1.2 FP8 temporal upscaling** on UE 5.6.1 Linux x86-64. Verified on Radeon RX 9070 XT / GFX1201 (RDNA 4), Mesa RADV 26.3.1, Vulkan 1.4.363. The UE application uses Vulkan 1.3 SM6. The vendor provider ID was `f5a5ca1e01001002` in the standalone test, UE `-game`, PIE, and the cooked Linux game. The original downloads and installed engine source were kept intact.

## Done

- Audited the original AMD plugin, SDK, UE Vulkan RHI and both community implementations in [AUDIT.md](AUDIT.md). Imported a source-only copy of the AMD upscaling modules in this Git repository.
- Patched the pinned Linux bridge for RADV FP8, using the same AMD SDK 2.4.0 signed Vulkan DLLs and the real GPU identity. Added a launch-time Vulkan layer to enable the missing device features on stock UE.
- Preserved AMD's scene-view and temporal integration, jitter, motion vectors, depth, history and quality/RCAS settings. The Linux path writes R32 depth alongside motion, takes external UE exposure, pins and verifies 4.1.2, and logs context, reset, dispatch and GPU timestamps. Other upscalers can be selected explicitly by disabling FSR for comparisons.
- Built and ran the independent moving test scene with checkerboard and thin geometry, an emissive object, translucency, a particle emitter, moving light and camera. Cooked and packaged it with `BuildCookRun`, ran the package, and captured a 1600×900 output frame. The exercise logged success for all five quality modes, a camera cut, and the viewport resize. Context destruction returned 0. `BuildPlugin` also succeeded for the Linux editor and Development/Shipping game configurations.

## Evidence

- Standalone: all three upstream CTest suites passed. Vulkan readback (128×72 → 256×144) passed on graphics and compute queues with zero validation errors. Outputs were byte-identical between queues. The three-frame accumulated output differed from a reset with the same input; gradient MAE was **0.002071** accumulated and **0.001726** reset. Warm dispatches were about **0.08–0.10 ms** by Vulkan timestamps. The upstream `ffxasync` workload reported **0.87 ms** at 1080p and **2.62 ms** at 4K in Quality mode (its own throughput metric).
- Unreal `-game`: 854×481 → 1280×720 Quality was **0.33 ms** for the FSR dispatch by GPU timestamps. In a single matched 720p scene run per mode, median GPU frame time over 65 warm CSV samples was **1.86 ms FSR Quality**, **2.16 ms TSR at 66.667%**, **2.62 ms native resolution with TSR AA at 100%**. The screenshots preserve the scene composition and thin geometry. The particles are stochastic; this is a visual check, not pixel-exact comparison or a general performance ranking.
- A 118-frame 960×540 capture with motion blur disabled shows the moving cube occluding the background detail, particles crossing the translucent sphere, and camera motion (`artifacts/evidence/fsr4-motion.mp4`). A six-frame contact sheet was inspected for obvious trails or corrupted output.
- PIE: two offscreen sessions selected FSR 4.1.2, rendered and reset their contexts. The editor crashed during offscreen exit; the control with the FSR plugin disabled reproduced an exit failure in Slate/ICU. The standalone `-game` and packaged sessions exited successfully.
- Validation: fixed the FP8 feature/translation errors and enabled Vulkan memory-model device scope. The UE offscreen tests still reported stock descriptor, screenshot-backbuffer and device-shutdown errors that also occurred with FSR disabled. Clean standalone validation does not imply a warning-free engine run.
- The captures use UE's linear HDR scene color and reverse-Z depth, and show a tone-mapped PNG. HDR display output was not verified; the local Linux Vulkan RHI does not set `GRHISupportsHDROutput`. Long-sequence ghosting and motion-vector quality and additional GPUs/drivers remain to be verified.

Local results are in `artifacts/evidence/`; the cooked test is `artifacts/package/Linux/FsrVulkanTest.sh`. Launch instructions are in [README.md](README.md). An early development startup crash invoked this UE installation's configured crash reporter; subsequent crash-prone tests disabled unattended reporting or used a debugger.

## Next

Run longer visual sequences for disocclusion, ghosting, rapid exposure changes and viewport workflows. Verify the release on other Linux distributions and GPUs. Frame generation remains a separate milestone.
