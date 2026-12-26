# Project tree

```text
fsr4-unreal-linux/
├── .gitignore                         Generated output exclusions and signed SDK binary allowlist
├── AUDIT.md                           AMD source, SDK, Vulkan RHI and upstream feasibility audit
├── FILETREE.md                        Project tree
├── README.md                          Dependencies, build, launch and packaging instructions
├── SESSION.md                         Current milestone, evidence and next work
├── VULKAN_RENDERING.md                UE Vulkan wrong-view diagnosis and regression receipts
├── EnginePatches/                     Optional UE 5.6.1 source fixes (each folder: README + patch)
│   ├── README.md                      Index of the engine fixes and their status
│   ├── LICENSE                        Terms for the minimal engine diffs
│   ├── UE-5.6.1-Vulkan-secondary-state/            Re-record graphics state after secondary execution (+ apply tool)
│   ├── UE-5.6.1-Vulkan-swapchain-image-count/      VSync toggle on Wayland: recreate per-image semaphores
│   ├── UE-5.6.1-Vulkan-raytracing-geometry-swap/   RT geometry destroyed with a null device after RHIReplaceResources
│   ├── UE-5.6.1-SimpleStreamableAssetManager-push-race/  Use-after-free in TLocklessGrowingStorage::Push
│   ├── UE-5.6.1-RigLogic-reader-cache-race/        Race in the DNA reader's lazily built tables
│   └── UE-5.6.1-PSOPrecaching-in-editor/           Opt-in PSO precaching and compile-on-miss in editor builds
├── DriverPatches/
│   └── mesa-radv-r64-sampled/         RADV 64-bit integer sampled image fetches (needed for FSR 4 ML frame generation)
│       ├── autopatch/                 ue-radv-patch: rebuilds Unreal's private driver for each new Mesa (README, tests/, systemd/)
│       └── candidates/                AI-repaired patches, one per Mesa version, waiting for test and "accept"
├── Upstream/
│   ├── Epic-VulkanRHI-report.md        Unsubmitted Epic issue with evidence and reproduction
│   └── Forum-follow-up.md             Unsubmitted response to the related Vulkan thread
├── Config/
│   └── DefaultEngine.ini              Vulkan SM6, test map/mode and FSR defaults
├── FsrVulkanTest.uproject              Independent test project and plugin selection
├── fsr-gjtbub/                        Local upload handoff, excluded from the working repo
│   ├── source/                        Clean GitHub source copy and documentation
│   └── FSR-4.1.2-UE5.6.1-Linux-x86_64.zip  Installable GitHub Release asset
├── Native/
│   ├── CMakeLists.txt                 Builds the Vulkan feature layer
│   ├── VkLayer_FFX_fsr4_features.json Vulkan layer registration
│   ├── ffx-vk-linux-rdna4.patch       FP8 interoperability, frame generation support and standalone test changes
│   ├── fsr4_features.cpp              Vulkan device feature negotiation, verification and frame generation queues
│   ├── prepare.sh                    Checks both SDK DLLs and builds the pinned bridge and layer
│   ├── package-plugin.sh             Builds, checks, and zips the Linux release asset
│   └── run-with-fsr4.sh               Compatibility entry point for older launch commands
├── Plugins/FSR/
│   ├── FSR.uplugin                    Linux and Win64 upscaling and Linux frame generation module manifest
│   ├── README.md                      Install and launch the standalone plugin
│   ├── CHANGELOG.md                   Plugin versions and Vulkan repair notes
│   ├── LICENSE.txt                    AMD Unreal plugin MIT notice
│   ├── THIRD-PARTY-NOTICES.md          Redistributed components and license exceptions
│   ├── AMD-SDK-3RDPARTY.md             Unmodified upstream SDK third-party notice
│   ├── SDK-SHA256SUMS                  Original signed loader, upscaler and frame generation checksums
│   ├── SDK-Win64-SHA256SUMS            Checksums for the four Win64 staged SDK DLLs
│   ├── ffx-vk-linux.LICENSE           Upstream bridge MIT notice
│   ├── Binaries/ThirdParty/Linux/
│   │   ├── amd_fidelityfx_loader_vk.dll    Original signed SDK 2.4 Vulkan loader
│   │   ├── amd_fidelityfx_upscaler_vk.dll  Original signed SDK 2.4 Vulkan upscaler
│   │   └── amd_fidelityfx_framegeneration_vk.dll  Original signed SDK 2.4 Vulkan frame generation (FSR 4.0.2 ML, FSR 3.1.6)
│   ├── Binaries/ThirdParty/Win64/
│   │   ├── amd_fidelityfx_loader_dx12.dll   Original signed SDK 2.4 DirectX 12 loader
│   │   └── amd_fidelityfx_upscaler_dx12.dll Original signed SDK 2.4 DirectX 12 upscaler
│   ├── Config/
│   │   ├── FilterPlugin.ini           Shared notices and packaging rules
│   │   ├── FilterPluginLinux.ini      Linux bridge, Vulkan DLLs and launcher allowlist
│   │   └── FilterPluginWin64.ini      Win64 DirectX 12 and Vulkan SDK allowlist
│   ├── Resources/Icon128.png          AMD plugin icon
│   ├── Tools/run-with-fsr4.sh          Compatibility entry point for older launch commands
│   ├── Shaders/Private/
│   │   ├── PostProcessFFX_FSRConvertVelocity.usf     Converts UE motion and copies reverse-Z depth
│   │   ├── PostProcessFFX_FSRCopyExposure.usf        Copies UE eye adaptation to a scalar texture
│   │   ├── PostProcessFFX_FSRCreateReactiveMask.usf  AMD optional mask generation
│   │   └── PostProcessFFX_FSRDeDither.usf            AMD scene-color preprocessing
│   └── Source/
│       ├── FFXShared/                  Shared backend interface and SDK provider enumeration/verification
│       ├── FFXFSRApi/                  AMD FSR SDK declaration wrapper
│       ├── FFXFSRSettings/             AMD settings UI, gameplay API and read-only runtime CVars
│       │   ├── Public/FFXFSRRuntimeLibrary.h    Blueprint and C++ provider settings and status
│       │   └── Private/FFXFSRRuntimeLibrary.cpp Runtime status publication and CVars
│       ├── FFXFSRTemporalUpscaling/    AMD renderer integration, history and input passes
│       ├── FFXD3D12Backend/
│       │   ├── FFXD3D12Backend.Build.cs         Win64 D3D12RHI dependencies and SDK staging
│       │   └── Private/FFXD3D12Backend.cpp       SDK device, resources, dispatch and teardown
│       ├── FFXFrameGeneration/         Linux module (PostSplashScreen) that installs frame generation before the first swapchain
│       ├── FFXVulkanBackend/
│       │   ├── FFXVulkanBackend.Build.cs          VulkanRHI dependencies and runtime staging
│       │   ├── Private/FFXVulkanBackend.cpp       Provider load/pin/check, native Vulkan dispatch, timing and teardown
│       │   └── Private/FFXVulkanFrameGeneration.{h,cpp}  Swapchain hook, per-frame prepare, modes, status and health
│       └── fidelityfx-sdk/            Imported AMD SDK API headers, shared support code and license
└── Source/
    ├── FsrVulkanTest.Target.cs         Linux game target
    ├── FsrVulkanTestEditor.Target.cs   Linux editor target
    └── FsrVulkanTest/
        ├── FsrVulkanTest.Build.cs      Test game dependencies
        ├── FsrVulkanTest.cpp           Game module registration
        ├── FsrVulkanTestMode.h         Test scene state and input declarations
        ├── FsrVulkanTestMode.cpp       Animated scene, quality/provider exercises and capture
        └── VulkanSecondaryStateRepro.{h,cpp}  Engine-only parallel raster probe with pixel readback
```

- `LICENSE`: MIT license for the project's own code (third-party parts keep their own notices)
