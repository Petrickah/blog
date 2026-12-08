---
title: "Gram Engine — Episode 5: Make It Real Time"
date: 2026-12-08T18:37:00+02:00
draft: false
series: ["gram-engine"]
tags: [game-engine, vulkan, ray-tracing, denoising, oidn, temporal-reprojection, real-time-rendering, blog-series]
summary: "Episode 5 takes Gram's path tracer from noisy single-sample frames to a sustained 30 FPS target, with OIDN, hardware ray tracing and a temporal history, while documenting the moving blotches that remain."
rssTeaser: false
teaser: |
  A path tracer that looks right after thousands of samples is a still-image renderer. I wanted Gram to produce a clean image at every frame, with the camera and an object moving. The target was 30 frames per second at 1080p, with one sample per pixel, on an RTX 5060 Ti. A denoiser could clean a noisy frame, but it also cost time. Hardware ray tracing could make the rays faster, but fast noise was still noise. The parts had to work together without leaving flicker or trails behind the moving scene.

  I started by making the comparisons repeatable. The captures recorded which scene, ray-tracing path and denoiser produced them. Then an NVIDIA-only bug appeared as black pixels in two scenes. A rough-glass ray at the critical angle was treated as a refraction by my test and as total internal reflection by NVIDIA's function. The zero direction became a NaN and the accumulation kept it. Once that was fixed, the denoiser had a fair image to work with.

  I chose Intel Open Image Denoise, the same library used by Blender's Cycles. Its first one-sample images showed me why the guides mattered. When the albedo and normal came from the pixel center, edges stepped. When I marked noisy guides as clean, outlines dotted. Taking the guides from the same rays as the color, while telling OIDN they were noisy, made the edges smooth. The image still flickered in motion because OIDN judges each frame on its own.

  The moving scene needed a fixed rhythm. The Stanford dragon stayed still under its model terms; Blender's Suzanne spun beside it, while the camera orbited on a repeatable path. At first, any movement rebuilt the whole triangle tree. I replaced that with a tree per mesh and a small tree over the moving instances. In a separate 20-second Release comparison on the Windows RTX 5060 Ti at 1920×1080, one sample per pixel and no denoiser, the software BVH took 68.50 ms per RayTracer pass on the still dragon scene; ray queries took 5.14 ms, and the pipeline took 5.13 ms.

  The temporal pass moved history to where objects had been in the previous frame, using motion vectors and depth to reject the wrong surface. The glass pane first made ghosts of the room behind it. Then bilinear depth at a silhouette made every edge reject its history. And OIDN put a satin-like grain back into a temporally filtered image because the noise no longer looked independent from pixel to pixel. Cleaning each raw frame first, then reprojection, gave a smoother result.

  At full orbit speed, the remaining trails came from blended edge colors paired with the background's depth. I clamped history to the current 3×3 color range. The exact range brought OIDN's flat-wall blotches back, so I widened it by 15%. Two 20-second tests on the RTX 5060 Ti reached 33.1 and 34.6 FPS at 1080p, one sample per pixel, with OIDN and temporal accumulation; the slowest one-second interval was 32.5 FPS. The Mac left the real-time target, and the moving OIDN blotches remained visible in the final image. The full article follows the measurement and debugging trail: [Gram Engine — Episode 5: Make It Real Time](/posts/gram-engine-05-make-it-real-time/).
---

At the end of [Episode 4: Where the Sun Went, Lighting, GGX, and MIS](/posts/gram-engine-04-where-the-sun-went-lighting-ggx-and-mis/), the broad surfaces in Gram and Blender were within a few percent of each other. That still image took thousands of samples. A clean picture was one thing; a clean image every frame, with the camera and an object moving, was another.

I set the target before changing the renderer: sustained 30 FPS at 1920×1080, one sample per pixel, on an RTX 5060 Ti in Release. A denoiser could remove noise, but its own work cost time. Hardware ray tracing could make the rays cheaper, but fast noise was still noise. The moving scene also had to stop leaving trails behind it.

## A comparison I could trust

Before comparing paths, I wanted every capture to say what produced it. Claude added the scene, ray-tracing path, denoiser and disabled-pass settings to each recording and capture, beside the resolution, samples and bounce limits. A capture could now keep its settings in a JSON file, and a benchmark could switch passes off without relying on the editor.

Two 256-sample compute baselines on `random-objects`, at 1920×1080 on the RTX 5060 Ti with denoising off, used the same settings. Their frame-time readings were 61.7 ms and 61.3 ms, and the captured images were identical bit for bit. The matching settings and pixels gave the path comparisons that followed a reliable baseline.

The same measurement work found a more visible problem. After 4096 accumulated samples with denoising off, the RTX showed 64 black pixels in `random-objects` and 54 in the Cornell box. The Mac did not show them. At the critical angle, my rough-glass code classified a ray as refracted, while NVIDIA's `refract()` returned a zero direction for total internal reflection. Normalizing that zero produced a NaN, which the accumulation kept as black. Claude traced and fixed the mismatch; the same 4096-sample checks then had zero pure-black pixels.

## A denoiser can clean one frame

I chose Intel Open Image Denoise, the same library Blender's Cycles uses, instead of writing a spatial denoiser from scratch. OIDN's RT filter works on a noisy color image and can use albedo and normal images as guides. Those guides tell it which changes belong to a surface and which are likely noise. OIDN is a library we integrated, not a denoiser I wrote; it has no Vulkan backend of its own.

I wrote the albedo and normal outputs and the first version of the denoising pass. Claude handled the dependency plumbing and rewrote the pass, including the platform-specific buffer-sharing path. On Windows, the Vulkan renderer could share device-local buffers with OIDN on CUDA instead of sending every image through host memory.

The guides took a few tries. At one sample per pixel, guides taken from the pixel center made edges look stair-stepped. Taking them from the same jittered rays as the color, then telling OIDN those noisy guides were clean, dotted the outlines. The version that stayed used those same rays with `cleanAux` off: the edges became smooth, though rough glass and flat walls still had blotches.

| Albedo guide | Normal guide |
|---|---|
| ![The albedo guide of the dragon scene, one sample per pixel](cornell-box-dragon-0-albedo.png) | ![The normal guide of the dragon scene, one sample per pixel](cornell-box-dragon-0-normal.png) |

*The two guides OIDN gets beside the color, at one sample per pixel: the surface's own color, and its normal mapped from [-1, 1] to color. Captured on the Mac's compute path, with the front glass pane removed: in front of the box, both guides would show only the pane.*

```hlsl
for (uint sampleCount = 0; sampleCount < Params.Samples; sampleCount++)
{
    float3 firstAlbedo, firstNormal;
    color  += RayColor(CalculateRay(Params, pixel, size), firstAlbedo, firstNormal) * Params.SampleScale;
    albedo += firstAlbedo * Params.SampleScale;
    normal += firstNormal * Params.SampleScale;
}
```

The problem was not only spatial. OIDN's RT filter is not temporally stable: it estimates every frame on its own, so a moving object flickered between slightly different guesses. Before dealing with that, I needed a scene that moved the same way in every run.

| Raw, one sample per pixel | OIDN, one sample per pixel |
|---|---|
| ![Raw path-traced dragon scene](cornell-box-dragon-1-raw-1spp.png) | ![Dragon scene after OIDN](cornell-box-dragon-2-oidn-1spp.png) |
| OIDN plus temporal history, 64 frames | 4096-sample reference |
| ![Dragon scene after OIDN and temporal accumulation](cornell-box-dragon-3-oidn-temporal.png) | ![Dragon scene accumulated to 4096 samples](cornell-box-dragon-4-reference-4096spp.png) |

*The same still Cornell-box scene with the Stanford dragon, on the ray-tracing pipeline. The first two images use one sample per pixel; the temporal image has 64 frames of history; the reference uses 4096 accumulated samples.*

## A scene that moved the same way twice

The test scene was a Cornell box, a static Stanford dragon and Blender's Suzanne moving beside it. The dragon stayed still because its terms do not allow animating it; Suzanne took the place of the bunny in the original plan. I wrote the `Transform` and `Camera` components and the Rust movement functions. Suzanne spins at 60 degrees per second, while the camera swings ±30 degrees around the scene every eight seconds. A fixed 1/60-second step in benchmark recordings makes the same frame show the same scene on each run.

The motion-vector view helped me read what the shader was doing. With the camera paused, the image was black. The orbit appeared red in the dragon scene; the bobbing spheres in the book scene were green. Black bands on the walls showed places near the dragon's depth that barely shifted in the image. My first version forgot to subtract the previous camera position, so it only made sense when the camera sat at the origin. Once corrected, the vectors described the movement I expected, now subtracting the previous camera position.

```hlsl
// Where this point was last frame: into the object's space, out through its previous transform.
const InstanceData inst  = Instances[primaryHit.Instance];
const float3       local = mul(inst.WorldToObject, float4(primaryHit.Position, 1.0f)).xyz;
prevPos = mul(inst.PrevObjectToWorld, float4(local, 1.0f)).xyz;

motion = float2(pixel + 0.5f) - PrevCameraProjection(prevPos - Params.PrevPosition, size, valid);
```

| Dragon scene | Book scene |
|---|---|
| ![Motion vectors shown as color in the dragon scene](motion-vectors-dragon.png) | ![Motion vectors shown as color in the book scene](motion-vectors-book.png) |

*The debug view maps motion to color: black while paused, red for the orbit in the dragon scene, green for the bobbing spheres in the book scene.*

## Keep the triangles still when an object moves

With the dragon in the scene, a move triggered a CPU-side rebuild of the whole triangle tree (about 81 ms for the 201,031-triangle dragon scene). That made motion expensive before the ray tracer had started tracing the frame.

The fix was two levels of bounding-volume hierarchy. I built a bottom-level tree (BLAS) for each mesh and a top-level tree (TLAS) over the mesh instances and their transforms. The mesh trees stay in place; a moving Suzanne only requires rebuilding the small tree over the objects. Claude had refactored the existing BVH into a shared forest and built the buffer plumbing. I implemented the per-geometry BLAS and the per-frame TLAS update; Claude wrote the two-level shader traversal and removed the old world-space triangle path. On the dragon scene, moving an object went from rebuilding the full tree to rebuilding the TLAS in about 0.003 ms per move.

That tree was also the shape the hardware ray-tracing APIs needed. The image could now be traced three ways: a software BVH walk, a ray query inside the compute shader, or a separate ray-tracing pipeline.

## Three ways to trace the same scene

A ray query kept the same compute kernel and replaced only the software walk through the BVH with the GPU's traversal. I built the hardware acceleration structures (BLAS/TLAS) and wrote the ray-query logic in the shader. I asked Claude to guide me through the ray-query step: “Make the change to `Primitives` and guide me. You are my replacement for the tutorial.” Claude made the `Primitives` change and handled the Vulkan capability checks, extensions and plumbing that made the path available on the RTX. The Mac had no Vulkan ray-query support through either of its drivers.

The compute path uses this inline query:

```hlsl
RayQuery<RAY_FLAG_FORCE_OPAQUE> q;
q.TraceRayInline(Scene, flags, 0xFF, rayDesc);
while (q.Proceed()) { /* Nothing to decide; using Opaque Geometry */ };

if (q.CommittedStatus() == COMMITTED_TRIANGLE_HIT)
{
    const InstanceData instance = Instances [q.CommittedInstanceID()];
    const GeometryData geometry = Geometries[instance.Geometry];
    const uint   hitPrimitive   = geometry.FirstPrimitive + q.CommittedPrimitiveIndex();
    hitRecord = TriangleHit(hitPrimitive, instance.Material, ray,
                            q.CommittedRayT(), q.CommittedTriangleBarycentrics(),
                            q.CommittedTriangleFrontFace());
}
```

I wrote the separate ray-tracing pipeline: `VulkanPipeline::RayTracing` and its `createRayTracingPipelineKHR` call, the shader binding table, `traceRaysKHR`, and the raygen, miss and closest-hit shaders. Claude had moved the shared path tracer into `PathTracing.hlsli`, added the `RayTracing` stage and shader-library loading in `.pass.ron`, and built `RayTracingScene`, the shared scene object both paths use.

The pipeline path asks the same question in one call:

```hlsl
TraceRay(Scene, flags, 0xFF, 0, 0, 0, rayDesc, payload);
```

For the comparison below, each Windows Release recording used the RTX 5060 Ti, 1920×1080, one sample per pixel, no denoiser, and the same 20-second benchmark. The table reports the **RayTracer pass time in milliseconds**, not whole-frame FPS.

| Scene, still | Ray-tracing pipeline | Ray query | Software BVH |
|---|---:|---:|---:|
| Cornell box with dragon | 5.13 ms | 5.14 ms | 68.50 ms |
| `random-objects` | 3.79 ms | 4.00 ms | 45.13 ms |

| Pipeline | Ray query | Compute with software BVH |
|---|---|---|
| ![Dragon scene traced by the pipeline](dragon-pipeline.png) | ![Dragon scene traced with ray queries](dragon-ray-query.png) | ![Dragon scene traced with the software BVH](dragon-compute.png) |

*Same still dragon scene, 4096-sample captures with matching settings; the differences are noise.*

The pipeline and ray-query captures differed by a mean of 0.015 per 8-bit channel. The hardware paths took about five milliseconds for the dragon's ray-tracing pass; the software BVH took 68.5 ms.

## Keep history in motion

Temporal accumulation keeps color from earlier frames and reprojects it to where each point appears now. Motion vectors give the previous screen position; depth rejects a history sample if it belonged to something else or was not visible before. I wrote the vectors and temporal shader, including the history blend and depth checks. Claude wrote the temporal pass scaffolding and the frame-state plumbing.

The first ghost came from the glass pane in front of the box. Its motion and depth belonged to the pane, but I was using them for the dragon and the room behind it. The primary ray now passes through smooth glass to find the surface behind it for motion and depth. The temporal shader also stopped trusting a bilinear depth value blended across an edge: it checks the four neighboring history pixels against their own depths before blending them.

```hlsl
for (int i = 0; i < 4; i++)
{
    const int2 offset = int2(i & 1, i >> 1);   // (0,0) (1,0) (0,1) (1,1)
    const int2 p      = base + offset;

    const float historyDepth = HistoryDepth.Load(int3(p, 0)).r;
    if (abs(historyDepth - depth) > Params.DepthTolerance * depth) continue;   // another surface

    const float w = (offset.x == 1 ? f.x : 1.0f - f.x) * (offset.y == 1 ? f.y : 1.0f - f.y);
    history += History.Load(int3(p, 0)) * w;
    weights += w;
}
```

OIDN caused a stranger artifact when I ran it on the temporal result. The history's noise had already been resampled across pixels, so it was spatially correlated. OIDN was trained to remove independent pixel noise and treated those soft specks as texture. The moving image had a satin-like grain. The order changed: OIDN cleans the current frame first, and the temporal pass then combines the denoised frames.

OIDN finishes asynchronously, two or three frames behind the ray tracer. The temporal pass therefore needs the motion vectors and depth from the frame OIDN actually returned, not the newest frame. Claude wrote the four-frame ring that keeps those values aligned with the delayed color. With the correct frame paired to its vectors and depth, the temporal pass reduced the noise without leaving old silhouettes behind.

| OIDN on the temporal image | OIDN before the temporal pass |
|---|---|
| ![Satin-like grain when OIDN runs after temporal reprojection](oidn-compare.png) | ![The reversed order with denoising before temporal reprojection](order-compare.png) |

*The same moving-scene comparison: OIDN preserves the correlated grain when it receives the reprojected history; cleaning each frame first leaves a smoother image in motion.*

## Stop the history from dragging an edge

One flaw remained after reversing the order. At full camera speed, edges left trails beside the dragon and Suzanne, whether OIDN was on or off. An anti-aliased edge blends two colors, but its depth belongs to one surface. The history passed the depth test, then the wall's motion dragged the blended color across the frame.

I added a neighborhood clamp: limit the old color to the range of the current frame's 3×3 neighborhood. The exact min and max removed the trails but brought OIDN's blotches back on flat walls, where the neighborhood range was almost zero. I widened the range by 15% of the color. The blotches settled, and the stale edge color still fell outside the clamp. Without OIDN, the clamp stays off because a noisy frame would make its own range unreliable.

```hlsl
// lo and hi: the 3x3 neighbourhood's min and max in this frame
const float3 margin = Params.ClampMargin * hi;   // OIDN's small blotches stay inside, a dragged edge doesn't
history.rgb = clamp(history.rgb, lo - margin, hi + margin);
```

| No clamp | Exact neighborhood clamp | 15% margin |
|---|---|---|
| ![Motion trails before clamping history](trails.png) | ![Exact clamp removes the trails but restores OIDN blotches](clamp.png) | ![15 percent margin settles blotches and keeps trails away](margin.png) |

*Full-speed dragon orbit with the same scene. The 3×3 range clamp removes the trails; widening it by 15% of the color stops flat-wall blotches from returning.*

## The target, and the image that remained

The acceptance run used Windows, the RTX 5060 Ti, Release, 1920×1080, one sample per pixel, the ray-tracing pipeline, OIDN on CUDA in balanced asynchronous mode with shared memory, and the temporal pass. The dragon stayed still, Suzanne spun, and the camera repeated its orbit on a fixed 1/60-second step. Each run lasted 20 seconds.

| Run | Ray-tracing pass | Denoise copy pass | Temporal pass | Frame | FPS |
|---|---:|---:|---:|---:|---:|
| 1 | 6.00 ms | 3.97 ms | 2.68 ms | 30.2 ms | 33.1 |
| 2 | 5.72 ms | 3.88 ms | 2.68 ms | 28.9 ms | 34.6 |

![DoD benchmark graph for the two 20-second runs](dod.png)

*Two 20-second runs; the FPS axis starts at zero.*

The Denoise column measures Vulkan's copies, not OIDN's whole network. The network runs in CUDA outside Vulkan's timestamps, and the frame time includes waiting for it. Across the two runs, the slowest one-second interval was 32.5 FPS; the slowest single frame was 33.6 ms. The sustained 30-FPS target was met, and the final temporal pass left no trails in the measured orbit.

I dropped the Mac from the definition of done. The M4 Pro exposes neither ray queries nor a ray-tracing pipeline through the Vulkan drivers used for this test. I had disabled the compute tracer after its comparison, and I did not want to write a separate Metal renderer. In a separate M4 Pro/MoltenVK Release run on `random-objects` at 1920×1080, 100% render scale, one sample per pixel, OIDN balanced and asynchronous, sharing Vulkan memory with Metal reduced the frame from 158.8 ms through host memory to 147.5 ms. The exercise had done its job: I could see for myself why these technologies exist and why a hand-written compute-shader path tracer would be useful, but would not reach real time.

The result is real time on the RTX under the stated settings. The trails are gone. OIDN's blotches still move through the image.

### References

- Intel, [Open Image Denoise documentation](https://www.openimagedenoise.org/documentation.html), version 2.5.1.
- Stanford Computer Graphics Laboratory, [3D Scanning Repository](https://graphics.stanford.edu/data/3Dscanrep/), model-use terms.
