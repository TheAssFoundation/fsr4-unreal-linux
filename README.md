# Unified FSR upscaling and frame generation for Unreal Engine 5.6.1
<img width="731" height="414" alt="Screenshot_20261211_032312" src="https://github.com/user-attachments/assets/1e8b359e-f6ba-4f1b-99c2-727834b2580b" />


An unofficial community extension of AMD's Unreal plugin with one temporal upscaler for **FSR 4.1.2 ML** and **FSR 3.1 compute**, plus **FSR frame generation on Linux Vulkan** with both of AMD's models: **FSR 4.0.2 ML** and **FSR 3.1.6**. The Linux Vulkan backend uses [ffx-vk-linux](https://github.com/DuIslingr/ffx-vk-linux) to load AMD's original signed Vulkan DLLs in-process; Unreal and Vulkan run natively. Win64 uses AMD's native SDK binaries.

**Current state (December 2026):** upscaling and frame generation run in production in a UE 5.6.1 game on Linux: 4K output, native Wayland, HDR10 and VRR on the desktop, both upscalers and both frame generation models (2.00 presented frames per rendered frame in the automated runs). The repository also collects the Unreal [engine fixes](#engine-fixes-ue-561) and the [RADV driver fix](DriverPatches/mesa-radv-r64-sampled/README.md) that this needed, and documents the [native Wayland editor and HDR10 setup](#native-wayland-and-hdr10).

## Platforms and hardware

| Platform / backend | Providers | Validation |
| --- | --- | --- |
| Linux x86-64 / Vulkan SM6 | Upscaling: FSR 4.1.2 and FSR 3.1.6. Frame generation: FSR 4.0.2 ML and FSR 3.1.6 | CachyOS, KDE Plasma 6 (KWin, Wayland), Radeon RX 9070 XT, Mesa RADV 26.3.1, UE 5.6.1 CL 44394996. Both upscalers checked with native HDR10 and SDR; compute also with FP8 intentionally disabled. Frame generation in a standalone game on the desktop at 4K with HDR10 and VRR, and in automated 1080p/4K runs. FSR 4 ML frame generation needs the [RADV fix](DriverPatches/mesa-radv-r64-sampled/README.md). |
| Win64 / DirectX 12 | FSR 4.1.2 or FSR 3.1, subject to the SDK's device/driver enumeration | Implementation and SDK staging included. The installed Linux UE distribution rejects Win64 builds; compilation and runtime are unverified. |
| Win64 / Vulkan | FSR 3.1 when enumerated | Native SDK backend and staging included; compilation and runtime are unverified. This path does not enable the Vulkan ML feature chain. |

Linux ML needs the SDK's exact `4.1.2` provider (`f5a5ca1e01001002`) plus FP8, cooperative matrices and the enabled Vulkan features checked by the bundled layer. The compute path has no FP8 gate or vendor whitelist, and is available when the SDK enumerates a `3.1.x` provider for the actual device and backend. NVIDIA, Intel and other AMD GPUs have not been runtime-tested here. Frame generation is implemented for Linux Vulkan only; Win64 has no frame generation path. There is no DirectX 11 backend. See [AUDIT.md](AUDIT.md) for the original Linux port.

## Install the release

1. Extract the matching build into your project's `Plugins/` folder, so the descriptor is `YourProject/Plugins/FSR/FSR.uplugin`. Keep the full repository outside Unreal's plugin directories.
2. Enable **FSR**. Use TSR or temporal AA with temporal upsampling. Select Vulkan SM6 (`SF_VULKAN_SM6`) on Linux; use DirectX 12 on Windows to make ML eligible.
3. Restart Unreal. Choose the provider, quality and sharpness under **Project Settings → Plugins → FSR Upscaling**. PIE, standalone, and packaged games use these settings. Level editor and asset preview viewports use Unreal’s native renderer by default.

The Linux package contains only Linux Vulkan runtime assets and their notices. The prebuilt bridge from CachyOS needs compatible system libraries (including glibc 2.43, OpenSSL 4.1, SPIRV-Tools and libdrm). Rebuild the native runtime against your distro if needed.

Release `v4.2.0-linux` includes frame generation. The earlier `v4.1.2-linux` archive is upscaling only.

For UE 5.6.1 Linux Vulkan projects, review the [engine fixes](#engine-fixes-ue-561) and apply the ones your project needs before qualifying your game. The packaging helper does not patch Unreal. A matching engine CL or plugin version is insufficient to detect the repair in a running binary.

## Build from source on Linux

1. The native bridge and layer build needs Git, CMake, a C++20 x86-64 GCC/Clang, Python 3, current Vulkan headers/loader and `vk.xml`, OpenSSL, libdrm with libdrm_amdgpu, SPIRV-Headers, and SPIRV-Tools. `glslc` enables the optional upstream benchmark. Recent headers are needed to compile the ML layer; the compute backend can run on a device without FP8, subject to SDK support.
   On CachyOS, SPIRV-Headers and the optional Khronos layer are in `spirv-headers` and `vulkan-validation-layers`.
2. From this repository, build and stage the bridge and layer. The script verifies both SDK DLL hashes, applies the patch to a pinned upstream revision, and runs the upstream tests.

   ```bash
   bash Native/prepare.sh
   ```

   The source distribution includes both signed DLLs. To restore them from a local [AMD FSR SDK 2.4.0](https://gpuopen.com/amd-fsr-sdk/) instead, pass its root as the optional argument to `Native/prepare.sh`.

3. Build the independent editor target:

   ```bash
   UE="$HOME/Documents/Linux_Unreal_Engine_5.6.1"
   "$UE/Engine/Build/BatchFiles/Linux/Build.sh" FsrVulkanTestEditor Linux Development \
     -Project="$PWD/FsrVulkanTest.uproject"
   ```

4. Launch the game view or remove `-game` for the editor and use Play in Editor.

   ```bash
   "$UE/Engine/Binaries/Linux/UnrealEditor" \
     "$PWD/FsrVulkanTest.uproject" -vulkan -game
   ```

    The plugin's `PostConfigInit` module enables its bundled implicit layer only inside the Unreal process, before device creation. The layer does not need system registration, a special launch command, or an engine edit. Use `DISABLE_UE_FSR4_VULKAN_LAYER=1` for a controlled test on a Vulkan device without enabled ML features. To re-enable the layer, **unset** that variable.

## Build from source on Windows

On a Windows UE 5.6.1 installation with the matching Visual Studio C++ toolchain and Windows SDK, point `$UE` to the engine installation and run from the repository root:

```powershell
& "$UE\Engine\Build\BatchFiles\RunUAT.bat" BuildPlugin `
  "-Plugin=$PWD\Plugins\FSR\FSR.uplugin" "-Package=$PWD\artifacts\Win64" -TargetPlatforms=Win64 -NoP4
```

Win64 stages the signed DirectX 12 loader and upscaler, and copies the byte-identical Vulkan pair into the Win64 runtime directory. No Vulkan layer, Linux `.so`, or frame-generation library is needed on Windows. See [the SDK notices](Plugins/FSR/THIRD-PARTY-NOTICES.md) and [the Win64 checksums](Plugins/FSR/SDK-Win64-SHA256SUMS).
The test project targets D3D12 SM6 (`-d3d12`) and Vulkan SM6 (`-vulkan`) on Win64.

## Select a provider and report status

`r.FidelityFX.FSR.Enabled` remains the master switch. `r.FidelityFX.FSR.RequestProvider` accepts:

| Value | Mode |
| ---: | --- |
| `0` | Automatic: prefer verified FSR 4.1.2, otherwise use an enumerated FSR 3.1 provider when ML capabilities are unavailable. |
| `4` | Explicit FSR 4.1.2 ML. |
| `3` | Explicit FSR 3.1 compute. |
| `1` | Disabled: leave temporal upscaling to Unreal. |

Explicit requests never substitute another FSR provider. A broken or missing runtime is reported as an error; it does not trigger a provider swap. Context creation pins the enumerated ID, then queries the SDK to confirm the selected provider. Context, resource, and dispatch errors identify the failing path. When switching, old contexts stay alive until their GPU work completes; temporal history is reset before reuse.

In C++ or Blueprint, use `UFFXFSRRuntimeLibrary::GetFSRRuntimeInfo()` to read the requested mode, backend, capabilities, ML diagnostic, and active version. The active version is empty until the selected provider first dispatches successfully. `SetFSRProviderMode()` changes the live request without changing the master switch. The read-only CVars are `r.FidelityFX.FSR.ActiveVersion`, `.ActiveBackend`, `.CapabilityStatus`, `.SupportsFSR412`, and `.SupportsFSR31`; capability CVars use `-1` until probed.

Use `r.FidelityFX.FSR.QualityMode` 0–4 for Native AA, Quality, Balanced, Performance and Ultra Performance (1.0×, 1.5×, 1.7×, 2.0×, 3.0×). `r.FidelityFX.FSR.Sharpness` controls RCAS. Both providers use the same UE history, exposure, reactive-mask and dynamic-resolution integration. The Linux Vulkan backend logs a warm GPU dispatch timestamp for each context; the Unreal GPU stat is `FSRUpscalingDispatch`.

## Reproduce the standalone proof

```bash
RUNTIME="$PWD/Plugins/FSR/Binaries/ThirdParty/Linux"
artifacts/bridge/ffxquery "$RUNTIME" --require-fsr4 --dispatch --validate --output /tmp/fsr4.ppm
artifacts/bridge/ffxquery "$RUNTIME" --require-fsr4 --dispatch --validate --compute-queue
artifacts/bridge/ffxasync "$RUNTIME" --fsr 4 --size 3840x2160 --ratio 1.5 --frames 120 --loads 0.5 --output rgba16f
```

The proof submits three consecutive frames, reads back the accumulated image, dispatches the same inputs with reset, and verifies that the accumulated and reset images differ and both match the test pattern. It reports the Vulkan GPU timestamps per dispatch.

## Unreal capture and packaging

The test game builds its scene from stock engine assets. Add `-RenderOffscreen -windowed -ResX=1280 -ResY=720 -FsrCapture=/absolute/path.png` for an automated capture and exit. `-FsrExercise` cycles through all quality modes, adds a camera cut, resizes to 1600×900 and sets sharpness. `-FsrProviderExercise` switches through Automatic → FSR 3.1 → FSR 4.1.2 → Disabled → Automatic and checks the runtime CVars after each change. Run it once normally and once with `DISABLE_UE_FSR4_VULKAN_LAYER=1` on Linux. Launch with `-vulkandebug` and a current Vulkan validation layer for driver diagnostics.

Both providers passed the independent quality/resize exercise. Warm dispatch samples for 854×481 → 1280×720 Quality were **0.31 ms** for 4.1.2 and **0.18 ms** for 3.1.6 on the RX 9070 XT. These are isolated dispatch timings. Stock UE 5.6.1 Linux Vulkan does not enable engine-controlled dynamic resolution, so the dynamic-resolution path was retained but could not be exercised on this installation.

To build and cook:

```bash
"$UE/Engine/Build/BatchFiles/RunUAT.sh" BuildCookRun \
  -project="$PWD/FsrVulkanTest.uproject" -targetplatform=Linux -clientconfig=Development \
  -map=/Engine/Maps/Entry -noP4 -unattended -build -cook -stage -pak -archive \
  -archivedirectory="$PWD/artifacts/package"

"$PWD/artifacts/package/Linux/FsrVulkanTest.sh" -vulkan
```

To build the **Linux release asset**, run `bash Native/package-plugin.sh "$UE"` after preparing the runtime. It builds the Linux plugin with UAT, checks the staged SDK DLLs, and writes `artifacts/FSR-4.2.0-linux-UE5.6.1-Linux-x86_64.zip` with `FSR/` as its top-level folder.

### Editor viewport policy

Gameplay requires the view family to render a game world into that world’s actual game viewport. Asset editors, Blueprint and material previews, thumbnails, scene captures, and other secondary views do not install FSR. The level editor’s **Game View** show flag does not turn its viewport into a gameplay viewport.

Use **Developer Settings → Experimental Level Editor Viewport FSR** (`r.FidelityFX.FSR.ExperimentalEditorViewport=1`) to try FSR in ordinary level editor viewports. This is a new opt-in; the old `EnabledInEditorViewport` setting does not activate it. On the repaired VulkanRHI, the user still observed angle-dependent apparent camera rubberbanding with editor FSR, while gameplay rendered correctly. The cause of that separate observation is unconfirmed. See [editor diagnosis](VULKAN_RENDERING.md#separate-editor-viewport-observation).

## Frame generation (Linux Vulkan)

Frame generation doubles the presented frame rate by inserting a generated frame between two rendered ones. It uses AMD's signed `amd_fidelityfx_framegeneration_vk.dll` (SDK 2.4.0), which holds both models, and AMD's frame generation swapchain 4.0.0. It is fed from the FSR upscaler pass every frame (depth, motion vectors, jitter, camera), so **FSR upscaling must be active**.

| `r.FidelityFX.FG.Mode` | Mode |
| ---: | --- |
| `0` | Off (default). |
| `1` | Automatic: FSR 4.0.2 ML when the Vulkan device was created with the FSR 4 feature set, otherwise FSR 3.1.6. |
| `3` | FSR 3.1.6 frame generation. Runs on stock Mesa. |
| `4` | FSR 4.0.2 ML frame generation. Needs RADV with the [64-bit sampled image fix](DriverPatches/mesa-radv-r64-sampled/README.md). |

Explicit requests never fall back. On stock RADV, use `3`: `1` and `4` pick ML on an RDNA 4 device, and the unpatched driver crashes when the ML pipeline is compiled.

**Turning it on.** The frame generation swapchain is a startup decision: start with `-FSRFrameGeneration`, or set `r.FidelityFX.FG.Mode` in `[ConsoleVariables]`, or store the player's choice as `[FidelityFX.FrameGeneration] Mode=<0|1|3|4>` in `GameUserSettings.ini` (read at startup, for a settings menu). `r.FidelityFX.FG.Swapchain` overrides that decision: `-1` follows the mode at startup (default), `0` never, `1` always, so frame generation can be switched on while the game runs. Once the swapchain is in place, `r.FidelityFX.FG.Mode` changes take effect immediately.

**Status.** `r.FidelityFX.FG.Status` says what frame generation is doing and why. `r.FidelityFX.FG.ActiveVersion` names the active model. `r.FidelityFX.FG.RenderedFPS` and `r.FidelityFX.FG.PresentedFPS` count rendered frames and frames that reached the display over the last second. A `FG health` log line every 5 s reports both rates, presents per frame, and bridge errors and refusals; it flags `UNHEALTHY` outside 1.8–2.2 presents per frame. Debug: `r.FidelityFX.FG.Debug` (1 tear lines on generated frames, 2 reset indicators, 4 present only generated frames), `r.FidelityFX.FG.AllowAsync`.

**How it works (no engine patch).** UE 5.6.1's VulkanRHI calls Vulkan through exported function pointers. The `FFXFrameGeneration` module (loading phase PostSplashScreen: after the RHI exists, before the game's first swapchain) replaces `vkCreateSwapchainKHR`, `vkDestroySwapchainKHR`, `vkGetSwapchainImagesKHR`, `vkAcquireNextImageKHR`, `vkQueuePresentKHR` and `vkQueueSubmit` with wrappers that hand the game's swapchain to AMD's frame generation swapchain through the bridge. AMD's frame generation threads get three queues of their own: the plugin's device layer adds them from the compute family Unreal leaves unused, so Unreal's own queue setup and async compute are unchanged. The game queue is shared through a lock that Unreal's `vkQueueSubmit` also takes. On swapchain recreation (resize, VSync, fullscreen) the old frame generation swapchain is torn down in order: generation off, wait for presents, destroy the contexts, then the swapchain.

**Bridge work this needed** (`Native/ffx-vk-linux-rdna4.patch`): the frame generation DLL's Windows imports, persistent callbacks into the DLL, per-queue submit functions, Windows *named* events (AMD names all three of its thread events; refusing them turned every handshake into a no-op and deadlocked the GPU), fair FIFO critical sections, a 10 MHz performance counter, and always-on refusal reporting plus `ffxvkGetStats` health counters.

**Tested:** both models at 1080p and 4K in a standalone game: 2.00 presents per rendered frame, 0 present errors, 0 refusals; 18 fast mode changes, resolution changes and exit while generating; a lower output resolution stretched to the window. On the desktop: 4K output, HDR10 and VRR with FSR 4 Ultra Performance and ML frame generation (rendered 35, presented 64 fps in a fully streamed city).

**Limits:** standalone and packaged games only; the editor and PIE are excluded. The HUD is interpolated with the scene (no HUD-less colour or UI texture is passed yet), so fast-changing HUD text can ghost. The view must fill the window. A packaged build with frame generation has not been staged and tested yet.

## Native Wayland and HDR10

**HDR10 on Linux needs native Wayland.** Under X11/XWayland, UE 5.6.1 on Linux has no HDR10 surface and renders SDR, and KDE scales the window (at 175% scaling a 4K screen gets a 2194×1234 picture). On native Wayland the editor and game get a real-resolution window and an HDR10 swapchain (`A2B10G10R10`, `VK_COLOR_SPACE_HDR10_ST2084_EXT`). Both upscalers and frame generation run there.

**The Wayland fix.** UE 5.6 bundles SDL 2.30.6. Its Wayland popups (menus and tooltips) give the `xdg_positioner` only an offset, never a size or anchor. KWin rejects that (`xdg_wm_base: error 5: xdg_positioner is incomplete`) and disconnects the editor within seconds. SDL2 never fixed this; SDL3 did. Hand the bundled SDL over to the system's `sdl2-compat`, which runs on SDL3, through SDL's dynamic API:

```bash
SDL_VIDEODRIVER=wayland SDL_DYNAMIC_API=/usr/lib/libSDL2-2.0.so.0 \
  "$UE/Engine/Binaries/Linux/UnrealEditor" "$PWD/YourProject.uproject"
```

Tested with sdl2-compat 2.32.74 on SDL3 3.4.22: menus, tooltips, docking, viewport and keyboard work, and the editor is faster than under XWayland. `Slate.EnableTooltips=0` alone only delays the crash until the first menu. After a disconnect the editor process can keep running without a window and holding its memory; check for it before relaunching. UE 5.8 ships SDL3 and needs none of this.

> **KDE Plasma: turn the virtual keyboard off.** With KDE's virtual keyboard (an input method) enabled, the keyboard does nothing in the editor viewport or in play, while a gamepad still works. Unreal calls `SDL_StartTextInput()` once at startup and never stops it, so on Wayland the whole editor counts as a focused text field and every key press arrives as text. Turn it off in **System Settings → Virtual Keyboard** (under Keyboard; or search for "virtual keyboard") by choosing **None** while you use Unreal. UE 5.8 behaves the same.

**Turning HDR10 on in UE 5.6.1.** Enable `r.AllowHDR=1` and call `UGameUserSettings::EnableHDRDisplayOutput(true, PeakNits)`. UE 5.6.1's Linux display-output selector does nothing, so also set `r.HDR.Display.OutputDevice` to `HDR_ACES_1000nit_ST2084` (3) and `r.HDR.Display.ColorGamut` to `Rec2020_D65` (2), and set them back to SDR (0/0) when HDR is turned off. UE 5.6's Vulkan RHI skips recreating a swapchain at its current size, so force a recreation after switching (resize the viewport by one pixel and back). Check first that the Wayland surface offers `VK_COLOR_SPACE_HDR10_ST2084_EXT` rather than assuming it.

**VSync on Wayland** needs the [swapchain image count fix](EnginePatches/UE-5.6.1-Vulkan-swapchain-image-count/README.md): toggling VSync while the game runs otherwise aborts on an engine assertion. With VSync on, the Vulkan RHI's two CPU frame pacers hold a 120 Hz display at 60 fps; `r.Vulkan.CPURenderthreadFramePacer=0` and `r.Vulkan.CPURHIThreadFramePacer=0` remove that cap.

## Engine fixes (UE 5.6.1)

Optional, independent Unreal Engine source patches found while taking this plugin into production on Linux Vulkan. The plugin works without them and does not install them; apply the ones your project needs and rebuild the named module. Details, symptoms and installed-build steps are in each folder and in [`EnginePatches/`](EnginePatches/README.md).

| Patch | Module | Fixes |
| --- | --- | --- |
| [Vulkan secondary state](EnginePatches/UE-5.6.1-Vulkan-secondary-state/README.md) | VulkanRHI | Viewport, scissor and pipeline state left undefined after parallel raster passes execute secondary command buffers (`VUID-…-07831/07832`): wrong-view or camera-angle-dependent black rendering. Hash-pinned, with apply/check/reverse tooling. |
| [Vulkan swapchain image count](EnginePatches/UE-5.6.1-Vulkan-swapchain-image-count/README.md) | VulkanRHI | `CreateSwapchain, image count is not expected to change` assertion when VSync is toggled on Wayland. |
| [Vulkan ray tracing geometry swap](EnginePatches/UE-5.6.1-Vulkan-raytracing-geometry-swap/README.md) | VulkanRHI | Crash destroying ray tracing geometry with a null device after `RHIReplaceResources` (hardware ray traced Lumen while streaming). |
| [Streamable asset manager push race](EnginePatches/UE-5.6.1-SimpleStreamableAssetManager-push-race/README.md) | Engine | Use-after-free in `TLocklessGrowingStorage::Push`: heap corruption and crashes in mimalloc under heavy streaming (City Sample / FastGeo). |
| [RigLogic reader cache race](EnginePatches/UE-5.6.1-RigLogic-reader-cache-race/README.md) | RigLogicLib | Data race in the DNA reader's lazily built tables: `ArrayNum >= 0` assertion when crowds sharing a MetaHuman face mesh spawn. |
| [PSO precaching in editor](EnginePatches/UE-5.6.1-PSOPrecaching-in-editor/README.md) | RHI | Opt-in PSO precaching in editor builds (PIE, `-game`), background compile-on-miss with skipped draws instead of a stalled frame, and keeping precompiled PSOs until first use on any GPU vendor. |

The [regression report](VULKAN_RENDERING.md) records the secondary-state validation. Other UE releases need their own source review and testing.

## Driver fix (Mesa RADV)

FSR 4.0.2 ML frame generation compiles a pipeline that fetches from a 64-bit integer *sampled* image, which stock RADV cannot compile; the driver crashes. [`DriverPatches/mesa-radv-r64-sampled`](DriverPatches/mesa-radv-r64-sampled/README.md) adds the missing support (tested on Mesa 26.3.1 as a rebuilt `vulkan-radeon`). Upscaling and FSR 3 frame generation do not need it.

## Licenses and credits

- This project's own code (`Source/`, `Native/` and every other file that carries no other notice) is under the MIT license in the top-level [LICENSE](LICENSE). The parts listed below keep their own licenses.
- AMD's [official Unreal plugin](https://gpuopen.com/learn/ue-fsr/) is the basis for this port and carries its own [MIT notice](Plugins/FSR/LICENSE.txt).
- The [bundled AMD SDK 2.4.0 license](Plugins/FSR/Source/fidelityfx-sdk/Kits/FidelityFX/docs/license.md) lists the Vulkan and DirectX 12 loader and upscaler DLLs and the Vulkan frame generation DLL under its MIT-style exception. These are redistributed unmodified.
- [ffx-vk-linux](https://github.com/DuIslingr/ffx-vk-linux) is MIT; see [its notice](Plugins/FSR/ffx-vk-linux.LICENSE). Local modifications, including frame generation, are in `Native/ffx-vk-linux-rdna4.patch`.
- The RADV patch in `DriverPatches/` is a patch to [Mesa](https://mesa3d.org/) and is under Mesa's MIT license. The engine patches in `EnginePatches/` are minimal diffs for Unreal Engine licensees; see [their license note](EnginePatches/LICENSE).
- See the [third-party notices](Plugins/FSR/THIRD-PARTY-NOTICES.md) for the bundled upstream texts and SDK binary checksums. The release uses Vulkan, OpenSSL, libdrm, and SPIRV-Tools from the system and has no Adrenalin driver dependency.

## GitHub metrics

[![TheAssFoundation GitHub metrics](https://raw.githubusercontent.com/TheAssFoundation/ass-reconnect/refs/heads/metrics/metrics.svg)](https://github.com/TheAssFoundation)
