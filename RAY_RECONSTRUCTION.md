# Ray reconstruction on native Linux Vulkan — go/no-go report

Phase 4 research, 2026-12-09. Research only: nothing in the upscaling or frame-generation paths was changed.
Hardware and software: RX 9070 XT, RADV, UE 5.6.1 (installed build with the local RHI / VulkanRHI / Engine module
patches), project ASSMAN (`ShrinkBallwoodBOTM`), AMD FSR SDK 2.4.0 at `~/projects/FidelityFX-SDK-2.4.0`.

## Verdict

**No-go for implementation now.** Three independent reasons, any one of which is enough:

1. **AMD FSR Ray Regeneration cannot run natively on Vulkan.** It exists only as a signed DirectX 12 DLL. There is
   no Vulkan build, no source, no shaders and no weights in any other form, and AMD has said nothing public about
   a Vulkan version.
2. **The prerequisite is not met.** The feature targets Lumen hardware ray traced reflections, and hardware ray
   tracing is switched off for Linux in this project because of two known engine crashes. It also halves the frame
   rate at the test spot.
3. **The upside is unproven.** At the test spot Lumen's reflections cost 0.8 to 1.7 ms and look clean in stills.
   AMD's own figure for denoising one specular signal is 2.57 ms at 1080p. A replacement denoiser would cost more
   than the whole effect does today, and no visible defect has been recorded for it to fix.

What is worth doing instead is in "Recommended path" below. It is cheap and keeps the door open.

## 1. Official Ray Regeneration on native Vulkan: blocked

### What ships (SDK 2.4.0, released 2026-10-28, the newest release on GitHub)

| Item | Finding | Evidence |
|---|---|---|
| Current version | AMD FSR Ray Regeneration 1.2.1 (2026-10-28). Earlier: 1.2.0 (2026-06-24), 1.1.0 (2026-03-18), 1.0.0 (2025-12-10) | `Kits/FidelityFX/docs/techniques/denoising.md` §7; GitHub releases v2.1.0 to v2.4.0 |
| Form | One signed binary: `Kits/FidelityFX/signedbin/amd_fidelityfx_denoiser_dx12.dll`, 8,993,552 bytes, SHA-256 `4ca5182d5c8a855441e0c82673716e4776f9afcfadfdb4225d2fc6113b0f853c` | local SDK |
| Source, shaders, weights | None outside that DLL. The SDK has the public headers (`Kits/FidelityFX/denoisers/include/ffx_denoiser.h`, `.hpp`), documentation and a DX12 sample that prepares inputs and composes outputs (`Samples/Denoisers/FidelityFX_Denoiser/dx12/`) | local SDK file list |
| Vulkan build | **None.** The upscaler and frame generation each have a `_vk.dll`; the denoiser and the radiance cache do not | `signedbin/` listing |
| Official API support | DirectX 12 + Shader Model 6.6, Windows 11, Radeon RX 9000 series or later | `denoising.md` §6; gpuopen.com/amd-fsr-rayregeneration "Requirements" |
| Explicit statement | "Vulkan® is currently not supported for Ray Regeneration and Neural Radiance Caching" | SDK `readme.md` known-issues table (same text on GitHub `main`) |
| Header | Device and command list are documented as `ID3D12Device` / `ID3D12GraphicsCommandList` only | `ffx_denoiser.h:176`, `:529` |
| Roadmap | No public statement found. GitHub issue #194 "No Vulkan, Linux, or RHI compatibility" (opened 2026-08-23) is open with no reply from AMD | github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK/issues/194 |
| Unreal plugin | AMD's UE plugin covers upscaling and frame generation. No Ray Regeneration integration for Unreal was found in the GPUOpen pages checked | gpuopen.com Redstone article, UE plugin page |

This is the "only form is a signed DX12 DLL" case from the handoff, so the item stops here. Running that DLL would
mean Direct3D 12 through a translation layer, which the native-Vulkan rule excludes. The method that made upscaling
and frame generation work on Linux, mapping AMD's *Vulkan* Windows DLL and bridging its C interface, has nothing
to map for the denoiser.

### License

`Kits/FidelityFX/docs/license.md` has a restrictive default ("binary form only", "No reverse engineering,
decompilation, or disassembly") and then a long list of files that are under MIT instead. The denoiser DLL is in
that MIT list (line 649), like the other signed DLLs. So redistribution of the unmodified DLL is permitted. That
does not change the outcome: the handoff forbids extracting or disassembling weights or shaders from it whatever
the license says, and the binary is DX12-only.

### A hint, not a promise

SDK 2.4 brought Vulkan to parity for the upscaler and frame generation, and its API notes say "Shader blob
decompression support added (currently only used on Vulkan®)". AMD is clearly doing Vulkan work in this SDK. A
`amd_fidelityfx_denoiser_vk.dll` in a later release is plausible. It is not announced. This is my inference.

### What it needs (for any future integration)

Inputs per dispatch (`denoising.md` §2.5.2): signed linear depth; motion vectors as previous-minus-current UV plus
a linear depth delta; normals octahedral-encoded with linear roughness and a material type in the same texture;
specular albedo and diffuse albedo (square-root encoded by default); jitter offsets; camera position delta; view
and unjittered projection matrices; render size; a frame index. For reflections: the indirect specular signal, RGB
radiance with ray hit distance in alpha, **without** the first-bounce albedo multiplied in.

Placement: it denoises at render resolution, before upscaling. It does no anti-aliasing and does not resolve
jitter; AMD says to run the upscaler after it (`denoising.md` §1.1). Frame generation comes after both.

Cost on an RX 9070 XT under DX12 (`denoising.md` §3.1.3), indirect specular only: 0.71 ms at 960x540, 2.57 ms at
1920x1080, 5.27 ms at 2560x1440.

## 2. Unreal integration map (UE 5.6.1, independent of the denoiser)

Short names: `LR.cpp` = `Engine/Source/Runtime/Renderer/Private/Lumen/LumenReflections.cpp`, `ILR.cpp` =
`.../Renderer/Private/IndirectLightRendering.cpp`, `DSR.cpp` = `.../Renderer/Private/DeferredShadingRenderer.cpp`.

### There is no plugin interface for this

- `IScreenSpaceDenoiser` (`Renderer/Private/ScreenSpaceDenoise.h`) has reflection hooks, but Lumen reflections never
  call it. Its call sites are screen-space reflections without Lumen, SSGI, ray traced AO and shadows
  (`ILR.cpp:2083-2098`, `:1193-1211`).
- The path tracer's denoiser registration (`Renderer/Public/PathTracingDenoiser.h`) is used only by the path tracer.
  All four in-tree denoiser plugins (NNEDenoiser, NFOR, OptiX, OIDN) register there.
- No scene view extension hook sits between Lumen tracing and the composite. `PostRenderBasePassDeferred` fires
  before reflections exist; `PrePostProcessPass` fires after they are already in scene colour (`DSR.cpp:3547`).
- `ITemporalUpscaler` receives colour, depth, velocity and exposure only: no reflection, albedo, normal or
  roughness inputs (`Renderer/Public/TemporalUpscaler.h:31-56`).
- A search of the engine source, plugins and shaders for DLSS / NGX / ray reconstruction hooks found none.

**Consequence: any external reflection denoiser needs an engine source change inside
`FDeferredShadingSceneRenderer::RenderLumenReflections` (`LR.cpp:1095`).** That is the Renderer module, which this
project does not build locally today (it builds RHI, VulkanRHI and Engine).

### Where the signal is

| Stage | Texture | Content | Resolution |
|---|---|---|---|
| Raw, one ray per traced pixel | `Lumen.Reflections.TraceRadiance` (RGB float, `LR.cpp:1277`) | Radiance, already pre-exposed and clamped to `r.Lumen.Reflections.MaxRayIntensity` (40) | scene extent ÷ `r.Lumen.Reflections.DownsampleFactor` (default 1) |
| | `Lumen.Reflections.TraceHit` (R16F, `LR.cpp:1281`) | Ray hit distance, sign = hit or miss, capped at the half-float maximum | same |
| | `Lumen.Reflections.ReflectionRayBuffer` (RGBA float, `LR.cpp:1192`) | Ray direction and cone angle (1/PDF) | same |
| After resolve, before temporal | `Lumen.Reflections.ResolvedSpecularIndirect` (`LR.cpp:1334`) | Radiance, upsampled and, by default, neighbour-filtered | full render resolution |
| | `Lumen.Reflections.ResolvedSpecularIndirectDepth` (`LR.cpp:1338`) | Minimum hit distance | full render resolution |

All of these are local to the function. Only the final texture is returned (`LR.cpp:1696`).

The stored reflection is incoming radiance without the surface BRDF; the composite multiplies by `EnvBRDF`
afterwards (`Shaders/Private/DiffuseIndirectComposite.usf:218-228`, `:580-595`). That matches the "first-bounce
albedo not applied" form AMD's denoiser expects.

### Lumen's own denoiser and how to bypass it

Three stages: resolve with spatial reconstruction, temporal accumulation, bilateral filter.

- `r.Lumen.Reflections.Temporal 0` removes the temporal and bilateral stages together and returns the resolved
  texture (`LR.cpp:1174`, `:1486-1488`). No source change needed.
- `r.Lumen.Reflections.ScreenSpaceReconstruction 0` removes the neighbour filter from the resolve. The resolve pass
  itself always runs.
- With both off and the downsample factor at 1, the output is a per-pixel copy of the raw trace.
- `r.Lumen.Reflections.BilateralFilter 0` only matters while temporal is on.
- With temporal off, pixels in tiles that need no reflection are left unwritten and may hold NaN. An external
  denoiser must mask them (`DiffuseIndirectComposite.usf:209-213`).
- These switches also affect water and front-layer translucency reflections, which share the function.

So double temporal filtering can be avoided cleanly with existing switches.

### Guide buffers

| AMD input | Available in UE at this stage | Work needed |
|---|---|---|
| Linear depth | Scene depth (`FSceneTextures::Depth`) | Convert to signed linear depth |
| Motion vectors + depth delta | `FSceneTextures::Velocity`, 16-bit RGBA with velocity depth when Lumen or ray tracing is supported (`VelocityRendering.cpp:382-397`) | Decode UE's encoding; same job the FSR upscaler pass already does for XY |
| Normals, roughness | GBuffer A (normal), GBuffer B (roughness) | Re-encode to octahedral + linear roughness in one texture |
| Diffuse albedo | GBuffer C base colour, GBuffer B metallic | `BaseColor * (1 - Metallic)` |
| Specular albedo | **No such texture.** Derived in shaders from specular, base colour and metallic (`DeferredShadingCommon.ush:750-751`) | A new pass: F0 plus the preintegrated BRDF table, as the composite does |
| Hit distance | `TraceHit` / `ResolvedSpecularIndirectDepth` | Pack into alpha of the signal |
| Exposure | `View.PreExposure`; radiance is stored pre-exposed | Divide out or pass consistently |
| Disocclusion | No standalone mask. Lumen computes rejection inline; `NumFramesAccumulated` exists only with its own temporal pass on | Rely on the denoiser's own reprojection |

### Order in the frame

Base pass → (velocities) → Lumen reflections traced, denoised and composited into scene colour → lights → fog →
water → translucency → post-processing, where TSR or the FSR upscaler runs (`PostProcessing.cpp:975-986`) →
tonemapping (`:1461`) → frame generation at present.

Reflections are finished at internal render resolution, in pre-exposed linear colour, upstream of the upscaler.
A decoupled denoiser such as Ray Regeneration fits that position exactly and would not touch the upscaler's or
frame generation's history. Lumen's shader comments note that it leans on the temporal upscaler to clean mirror
surfaces (`LumenReflectionDenoiserTemporal.usf:394-398`), so the upscaler is already part of the denoising chain.

### Vulkan specifics

- Async compute: `r.Lumen.Reflections.AsyncCompute` defaults to 0, and Vulkan never sets
  `SupportsAsyncRayTraceDispatch` (D3D12 only), so hit-lighting reflections always run on the graphics queue on
  Vulkan (`LR.cpp:276-281`, `:390-407`). A reflection denoiser would be a synchronous compute pass there.
- The Vulkan secondary-state patch and parallel rendering concern raster passes; the reflection passes are
  compute. No interaction found.

### A mismatch that matters for quality

AMD's guidance (`denoising.md` §5.1) describes a path-traced signal: white noise, uncorrelated samples, no
correlated reuse. Lumen's reflection signal is different in kind. It is one importance-sampled ray per pixel with
blue noise, screen traces that reuse the previous frame's scene colour, lighting at the hit point read from the
surface cache, and rough surfaces handed to the diffuse probes instead of being traced. The network was not
trained on that. Whether it would beat Lumen's own filter on this signal is unknown until tried.

## 3. Baseline (measured)

Standalone game, 1920x1080 output, storm weather, fixed camera on a wet street
(`Assman.Bench.Camera 64250 -214042 250 -2 -90`), 130 s settle. Tool:
`ShrinkBallwoodBOTM/SourceAssets/Tools/FSRBench/rr_baseline.py`. Pictures:
`ShrinkBallwoodBOTM/Saved/RayReconstruction/{software,hardware}/`, contact sheets
`street-sw-top-hw-bottom.jpg` and `road-crops-sw-top-hw-bottom.jpg` beside them.

| Lumen mode | Upscaling | Frame rate | GPU frame | `LumenReflections` | Ray tracing scene + dynamic geometry |
|---|---|---|---|---|---|
| Software (project's Linux setting) | FSR 4 Quality | 68.4 fps | 10.6 ms | 0.77 ms | none |
| Software | Native TSR | 54.9 fps | 14.7 ms | 1.36 ms | none |
| Hardware ray tracing | FSR 4 Quality | 30.5 fps | 19.2 ms | 1.12 ms | 0.58 + 0.25 ms |
| Hardware ray tracing | Native TSR | 27.8 fps | 23.1 ms | 1.74 ms | 0.55 + 0.24 ms |

- Hardware ray tracing more than halved the frame rate here. A 19 ms GPU frame does not explain 30 fps by
  itself, so part of the cost is elsewhere. I have not attributed it; the ray tracing instance caching and
  gathering that showed in the CPU profile add up to only about 1 to 4 ms.
- Hardware ray tracing kept about 380 MB of ray tracing geometry resident.
- The whole reflection effect, tracing plus Lumen's denoising, costs 0.8 to 1.7 ms. AMD's denoiser alone is
  quoted at 2.57 ms for the same resolution.
- **Noise:** no visible noise, shimmer or smearing in the still pictures in either mode. Stills cannot show
  temporal artifacts (boiling, shimmer in motion). **That was not measured**, and it is the measurement that would
  justify this work. Traffic was not identical between runs, so the pictures are not pixel-comparable.
- Hardware ray tracing ran this fixed spot without a crash. The project's notes record two crashes with it during
  streaming: an empty cached ray tracing LOD array at `RayTracing.cpp:1232`, and a null device in
  `FVulkanRayTracingGeometry`'s destructor after `RHIReplaceResources`. Linux is on `r.Vulkan.RayTracing=0` for
  that reason (`Config/Linux/LinuxEngine.ini`).

## 4. Alternative paths

| Option | ML? | License | Vulkan readiness | Maturity | Effort after the engine patch | Notes |
|---|---|---|---|---|---|---|
| Wait for an AMD Vulkan denoiser DLL | Yes | SDK license (DLL under MIT) | Does not exist | n/a | 3 to 5 weeks once it exists | Same bridge approach as upscaling. Unannounced |
| NVIDIA NRD (ReBLUR / ReLAX), v4.18.0 | **No, analytical** | NVIDIA RTX SDKs license (custom; redistribution terms must be read) | Source, D3D12 / Vulkan / D3D11 | Shipping in many games | 3 to 4 weeks | Must be labelled a conventional denoiser. Vendor-neutral code |
| AMD FidelityFX Reflection Denoiser (SDK v1.1.4) | **No, analytical** | MIT | HLSL and GLSL source | Older; SDK v1 line | 2 to 3 weeks | Same class of filter as Lumen's own. Little expected gain |
| Intel Open Image Denoise 2.5.1 | Yes | Apache-2.0 | No Vulkan. AMD GPUs through HIP (ROCm 6.4.2+) | Mature, for offline and interactive rendering | Not viable as a per-frame game pass | No temporal stability of its own; a second GPU API in the frame. Useful only as a reference tool |
| Custom network on Vulkan compute | Yes | Own | Would be written for it | Does not exist | 2 to 4 months, high risk | Needs a dataset and training: needs approval. See below |
| Tune Lumen itself | No | Engine | Yes | Shipping | Days | Hit lighting, accumulation length, reconstruction samples |

**Custom network, rough sizing (estimates, not measurements).** Dataset: on the order of 5,000 to 10,000 frame
pairs from Big City, each a one-ray reflection trace with guide buffers against a high-sample reference, across
weather, time of day and camera motion. Rendering the references would take a few hours on this machine. Training
a small recurrent or kernel-predicting network would take days, and needs a working training stack on this GPU,
which I have not verified. The largest cost is the runtime: an inference engine in Vulkan compute shaders, or
reuse of the FSR 4 FP8 path, which is AMD's proprietary network runner and not something to build on. An
independently trained denoiser must never be presented as AMD Ray Regeneration.

## 5. Recommended path

Do not start an implementation. In order:

1. **Measure temporal noise first** (about a day). Capture short frame sequences at the wet street and a car-paint
   shot, static and moving camera, and compute a per-pixel temporal variance in the reflective regions. If
   reflections are already stable, this whole phase can be closed.
2. **Decide whether hardware ray tracing is wanted on Linux at all.** It costs half the frame rate at the test
   spot and has two open crashes. Fixing those is its own piece of work and a prerequisite for anything here.
3. **Watch AMD's SDK releases for a Vulkan denoiser DLL.** If one appears, the official path opens and is the
   right one to take.
4. Only if step 1 shows a real defect and AMD has not shipped: evaluate NRD as a conventional denoiser, clearly
   labelled as such.

## 6. Integration plan (for whenever a denoiser is available)

1. Engine patch in `RenderLumenReflections`: a registration point after the resolve pass that hands out the
   resolved signal, the hit distance and the view, and takes back the denoised texture. Guarded by a console
   variable, off by default.
2. When the external denoiser is active: `r.Lumen.Reflections.Temporal 0` semantics for the opaque reflection
   pass only, so Lumen's temporal and bilateral stages are skipped and nothing is filtered twice. Water and
   translucency reflections keep Lumen's denoiser.
3. A preparation pass that builds the guide textures: signed linear depth, 2.5D motion vectors, octahedral
   normals with roughness, diffuse albedo, specular albedo, and the signal with hit distance in alpha. Mask
   unwritten pixels.
4. Dispatch at render resolution on the graphics queue, synchronous. Reset on camera cut.
5. Return the denoised radiance to the existing composite, which applies the BRDF as today.
6. Upscaler and frame generation unchanged and downstream.

Acceptance, per the handoff: it runs, the output is correct, it is stable through streaming, and the cost and the
noise reduction are measured against the baseline in section 3.

## 7. Effort and risk

All effort figures in this report are my estimates, not measurements.

| Path | Effort | Main risks |
|---|---|---|
| Official, once a Vulkan DLL exists | 3 to 5 weeks | Signal mismatch (Lumen is not a path tracer); 2.6 ms at 1080p against a 0.8 to 1.7 ms effect; Renderer module must be built locally |
| NRD | 3 to 4 weeks | Not ML; license terms; may not beat Lumen's own filter |
| Custom network | 2 to 4 months | Dataset, training stack on this GPU, writing an inference runtime; quality unknown |
| Hardware ray tracing stability (prerequisite) | Unknown until the two crashes are investigated | Engine bugs in VulkanRHI and the ray tracing instance cache |

## 8. Decisions needed from you

1. Close this phase as no-go for now, or keep it open pending the temporal noise measurement?
2. Do you want hardware ray tracing on Linux pursued at all, given the frame rate cost and the crashes?
3. If AMD ships a Vulkan denoiser DLL, do I have your go-ahead to take the official path?
4. Is a conventional denoiser (NRD), honestly labelled, of interest, or is this ML or nothing?
5. Is a custom-trained network ever on the table? It needs dataset generation and training, which need your
   approval.
6. May the Renderer module be added to the locally built engine modules? Every path here needs it.
