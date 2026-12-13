# Unified FSR upscaling and frame generation for Unreal Engine 5.6.1

Place `FSR` in `YourProject/Plugins/`, enable **FSR**, and use temporal AA or TSR with temporal upsampling enabled. The Linux release uses native Vulkan SM6 and activates its local Vulkan ML feature layer before the device is created. Adjust settings under **Project Settings → Plugins → FSR Upscaling**.

| Backend | Eligible providers | Verification |
| --- | --- | --- |
| Linux Vulkan SM6 | Upscaling: FSR 4.1.2 or FSR 3.1.6. Frame generation: FSR 4.0.2 ML or FSR 3.1.6 | All runtime-tested on RX 9070 XT / RADV 26.3.1, including compute with the ML layer disabled; frame generation on the desktop at 4K with HDR10 and VRR. |
| Win64 DirectX 12 | FSR 4.1.2 or FSR 3.1, if enumerated by the SDK | Implementation and staging included; compilation and runtime unverified. |
| Win64 Vulkan | FSR 3.1, if enumerated by the SDK | Implementation and staging included; compilation and runtime unverified. |

`r.FidelityFX.FSR.RequestProvider`: **0** Automatic, **4** FSR 4.1.2 ML, **3** FSR 3.1 compute, **1** Disabled. The existing `r.FidelityFX.FSR.Enabled` master switch still applies. Automatic uses compute when the device or backend cannot support ML; unexpected runtime errors remain errors. Explicit modes never substitute a different FSR provider. No NVIDIA or Intel GPU was available for validation.

Use `r.FidelityFX.FSR.QualityMode` (0–4) and `r.FidelityFX.FSR.Sharpness` (0–1) to tune upscaling. PIE, standalone, and packaged game viewports follow the requested gameplay provider. Editor level viewports, previews, thumbnails and scene captures use Unreal’s native path. For developer experiments, `r.FidelityFX.FSR.ExperimentalEditorViewport=1` opts in registered level editor viewports only. Angle-dependent apparent camera stalling has been reported with editor FSR even after the VulkanRHI repair; gameplay remains a separate path.

`UFFXFSRRuntimeLibrary` exposes **Get FSR Runtime Info** and **Set FSR Provider Mode** to C++ and Blueprint. The output log and read-only CVars `r.FidelityFX.FSR.ActiveVersion`, `.ActiveBackend`, `.CapabilityStatus`, `.SupportsFSR412`, and `.SupportsFSR31` report capabilities and the verified provider.

**Frame generation (Linux Vulkan, standalone and packaged games):** start with `-FSRFrameGeneration` or set `r.FidelityFX.FG.Mode` at startup: **0** Off, **1** Automatic (ML when the device has the FSR 4 feature set, else FSR 3), **3** FSR 3.1.6, **4** FSR 4.0.2 ML. FSR upscaling must be active. Status: `r.FidelityFX.FG.Status`, `.ActiveVersion`, `.RenderedFPS`, `.PresentedFPS`. FSR 4 ML frame generation needs RADV with the [64-bit sampled image fix](https://github.com/TheAssFoundation/fsr4-unreal-linux/tree/master/DriverPatches/mesa-radv-r64-sampled); on stock Mesa use mode 3. Not in the editor or PIE; the HUD is interpolated with the scene.

On Linux, run `ldd Binaries/ThirdParty/Linux/libffx_vk_linux.so` to check the bridge against your distro's system libraries. Rebuild it on the target distro with `Native/prepare.sh` from the source repository if needed. See [third-party notices](THIRD-PARTY-NOTICES.md) for SDK binary provenance and licensing.

Optional UE 5.6.1 engine fixes (Vulkan wrong-view rendering, VSync on Wayland, hardware ray tracing streaming crash, streaming heap corruption, RigLogic crowd race, PSO precaching in editor) are in the [source repository's EnginePatches](https://github.com/TheAssFoundation/fsr4-unreal-linux/tree/master/EnginePatches). They are engine source patches: installing the plugin does not apply them. Native Wayland, HDR10 and the KDE virtual keyboard note are in the [main README](https://github.com/TheAssFoundation/fsr4-unreal-linux#native-wayland-and-hdr10). See the [changelog](CHANGELOG.md).
