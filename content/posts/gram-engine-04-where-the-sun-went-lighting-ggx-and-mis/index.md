---
title: "Gram Engine — Episode 4: Where the Sun Went, Lighting, GGX, and MIS"
date: 2026-12-02T12:30:00+02:00
draft: false
series: ["gram-engine"]
tags: [game-engine, vulkan, hlsl, path-tracing, lighting, tone-mapping, ggx, multiple-importance-sampling, blog-series]
summary: "Episode 4 traces the lighting and material work from an 8-bit sky to extracted HDR sun, NEE, GGX, multiple importance sampling, rough glass and a kernel that runs the same scene in less time."
rssTeaser: false
teaser: |
  The shapes matched Blender, but the image still looked wrong. An emissive cube burned white instead of peach. The path tracer had triangles and materials now; what it lacked was a way to turn the light those materials carried into a picture that looked like the reference. The first fix was a tone curve. The bigger mystery was the sun: the HDR file contained a value of 153,000, but the loader had turned it into one.

  I wrote the tone-mapping shader as a post-process pass, with exposure, contrast, a curve and saturation. It can clip, use Reinhard or ACES, or use AgX, the transform Blender uses by default. AgX brought the emissive cube back into range. An alpha value of 1.74 with blending still subtracted the previous frame and left black speckles; I fixed that by returning alpha 1. Saturation at 2 turned the gold lime, because the bright channels clipped. The controls were doing what I asked. My setting was the problem.

  Then the comparison with Blender kept insisting something was missing. I had written light components and next-event estimation: after a diffuse hit, sample a light and send a shadow ray toward it. Claude rendered the `.blend` headlessly with each light source isolated. Two differences appeared in the scene data. The HDR sky had been read as 8-bit, so the sun's 153,000 peak was clipped to 1. And Blender's three point lights were disabled for rendering; Gram had added lights the reference did not use.

  The sun covered only 1,036 pixels in the sky. Extracting those pixels from the HDR, turning them into a directional light and painting the sky back behind them let a ray that reached the tiny disk see the same energy as a shadow ray could sample. It also created fireflies: a disk about 0.6 degrees wide is easy to miss by chance. That led to caustics, a Cornell box, and a frosted pane that looked like fog until I read its `.mtl`: alpha `0.25`, meaning three rays in four should pass through.

  The comparison tools made the images repeatable. Captures waited for a chosen sample count; the benchmark could record until that count and save its own screenshot. A light found by chance and one found with NEE agreed on the Cornell box's average. Fireflies that never settled were caustics, so the scene gained a switch for them.

  When the lights and glass went in, the kernel had become three times slower per pixel. A block for emissive area lights that never ran in `random-objects` cost 44 ms. The GPU compiler had inlined the BVH traversal at seven call sites and reserved registers for the largest branch in every thread. Claude removed duplicate traversal sites and measured the result. At 1920×1080, Release, 12 bounces and `GRAM_CAPTURE=200`, the `random-objects` kernel dropped from 120 ms to 63 ms; a separate Cornell-box capture dropped from 147 ms to 82 ms.

  I then wrote GGX metal, multiple importance sampling and the reflection/refraction weights for glass. The furnace test—white spheres in a white sky—caught a bad sphere normal outside the BSDF. MIS made the sun's glow under the gold icosphere smooth, and the glass weight brought the sun's highlight back to the cone. The final renders agree with Cycles on the large surfaces, while the remaining caustics, AgX saturation and high-roughness energy loss stay visible. The full article follows the path from the missing sun to [the finished lighting and materials story](/posts/gram-engine-04-where-the-sun-went-lighting-ggx-and-mis/).
---

The scene geometry matched. The image still did not. Blender's emissive cube looked peach; Gram's looked like a white cutout. The triangles were no longer the problem. Light values above one were reaching the display without a tone curve, and the path tracer still had to learn what the scene meant by a light.

[Episode 3: Triangles, Trees, and a Dark Spot](/posts/gram-engine-03-triangles-trees-and-a-dark-spot/) ends with the Blender camera on the loaded geometry. This part follows the light, the tone curve and the material math until the broad surfaces in the two renders sit within a few percent of Cycles.

## Put the light into a displayable range

The ray tracer accumulates linear light in a floating-point image. A display cannot show values without bound, so the first version simply clipped everything above one. The emissive cube became white even though Blender showed a peach surface.

I wrote a post-process pass that applies exposure, contrast, a curve and saturation before the image is resampled for display. Exposure is in stops: adding one stop multiplies the values by two. The curve can clip, use Reinhard or ACES, or use AgX. AgX is the minimal fit by Benjamin Wrensch to Troy Sobotka's AgX transform, the one Blender uses by default. Claude wired the controls and benchmark setting; I wrote the shader and connected its pass.

![The emissive cube before clipping and after AgX](01-tone-mapping-cubes-clipped-vs-agx.png)

Two bugs made the first picture worse. Exposure was applied twice. A post-process returned alpha 1.74 while blending was on, which subtracted part of the previous frame and left black speckles. The fix was not another lighting trick: apply exposure once and return alpha 1. Another review caught the matrix layout difference between GLSL and HLSL. I also pushed saturation to 2; bright color channels clipped, and the gold turned lime.

## Finding the sun in the sky

The next comparison kept saying that something was missing. I had written directional and point-light components and next-event estimation (NEE): at a diffuse hit, sample a light, send a shadow ray toward it and add its contribution if nothing blocks it. Claude wrote the light buffer and packing code. When the comparison still disagreed, I asked Claude to investigate the Blender scene source by source.

The first cause was the environment image, Poly Haven's CC0 *Autumn Field (Pure Sky)* HDR (`autumn_field_puresky_4k.hdr`). Its tiny sun's brightest values reached 153,000; the loader had read the map as 8-bit and clipped that peak to one. Converting the whole sky to float restored the peak, but then the sun appeared as fireflies: its disk was only about 0.6 degrees wide, so random path samples found it rarely and returned enormous values.

Claude extracted the bright region from the HDR at load time, made it a directional light, and painted the sky behind those pixels back over the disk. The extraction found 1,036 pixels; the measured sun was 29 degrees high, about 0.62 degrees wide, at roughly 8.5 W/m². A ray that reaches that disk now sees the same light the NEE shadow ray can sample.

![The 8-bit sky beside the HDR sky with its sun extracted](07-before-after-8bit-sky-vs-hdr-sun.png)

The second cause was in the `.blend`, not the renderer: its three point lights were disabled for rendering. Blender lit `random-objects` with the HDR sky alone; Gram had been adding point lights that Blender did not use. Claude rendered Blender headless with each source enabled separately and found the mismatch. With the disabled point lights removed, and both scenes lit by the sky, their large surfaces matched within a few percent. The comparison capture shows the point lights disabled in Blender beside the extra illumination Gram had added.

![Blender's disabled point lights compared with the same lights active in Gram](05-point-lights-blender-has-them-disabled.png)

The sun's brightness still made paths that found it through reflections and refractions noisy. A diffuse bounce followed by a gold or glass reflection and then the sun produced caustic fireflies, because the sun is about 46,000 times brighter than the sky. Caustics became a scene setting, off by default, like Cycles. In the 1920×1080 Cornell-box capture on the M4 Pro with MoltenVK, Release and V-Sync off, the measured frame time was 82.1 ms with caustics on and 81.9 ms with them off at 1,024 samples. Here they changed the weights, not the number of traced rays.

![Caustics enabled and disabled in the Cornell box at 2,048 samples](09-caustics-fireflies-on-vs-off.png)

*Side-by-side, Cornell box, 1920×1080, M4 Pro/MoltenVK, Release, V-Sync off; 2,048 samples in each image.*

Per-lobe bounce limits changed nothing measurable here.

## A pane that was not fog

I made a Cornell box in Blender: an emissive rectangle in the ceiling, a metal monkey and a frosted pane. Claude added the area-light representation and the scene selection at startup. At each diffuse hit, NEE picked one emissive triangle by power, chose a point on it and traced a shadow ray. Against the same light found only by a random path, the two averaged images agreed within one percent at 1,024 samples each in a 1920×1080 Cornell-box comparison on the M4 Pro with MoltenVK, Release and V-Sync off.

The first pane looked like fog. Tilting a GGX microfacet normal helped, and sampling that normal with the GGX distribution helped more. The actual answer was in the material file: the pane had alpha `0.25`, written as `d` in the `.mtl`. The loader had ignored it. Three rays out of four should pass straight through. That was why the pane was foggy, not because its rough-glass model needed a new approximation.

![The pane as fog in the first comparison](11-cornell-pane-as-fog.png)

![The same pane after its 0.25 alpha was read](13-cornell-pane-alpha-0.25.png)

*The Blender pane is denoised; the Gram image is not.*

![The Cornell box light found by chance compared with NEE, at 1,024 samples](14-cornell-light-by-chance-vs-nee.png)

*Side-by-side, Cornell box, 1920×1080, M4 Pro/MoltenVK, Release, V-Sync off; 1,024 samples for each lighting method.*

## The kernel got slow because of code that never ran

To compare images repeatably, Claude wrote a sample-count capture path at my request. *Take Picture* could wait for N samples; `GRAM_CAPTURE` used the same path and then quit, and benchmark runs could stop at a sample count and save their final image.

After the lights went in, the kernel became about 3.3 times slower per pixel. Turning the lights off saved only 0.6 ms in a 640×360-ray, six-bounce diagnostic on the M4 Pro with MoltenVK, Release and V-Sync off: 3.5 ms before the lighting changes, 11.4 ms after. I asked Claude to profile it rather than guess.

In a `GRAM_CAPTURE=200` run of `random-objects` at 1920×1080, 100% render scale, one sample per frame and 12 bounces on the M4 Pro with MoltenVK, Release and V-Sync off, compiling out the area-light block saved about 44 ms. That block never ran in this scene because it had no emissive mesh. Episode 3 had a branch that ran when it should not, because HLSL 2018 evaluates both sides of `?:`; here, a branch that never ran still cost registers. GPU compilers inline functions at each call site, duplicating the BVH traversal; the registers for the largest branch can stay reserved for every thread, lowering occupancy and leaving fewer rays to hide memory waits. The kernel had seven traversal copies.

Claude called `RayColor` once, used one shadow-ray call site per hit and made those walks stop at the first blocker. A single state-machine traversal and one shared stack were slower on the HLSL → SPIR-V → Metal path. Laine, Karras and Aila describe this megakernel trade-off; the capture showed its cost here.

With `GRAM_CAPTURE=200` under the same `random-objects` settings, the kernel fell from 120 ms to 63 ms. A separate 1920×1080 Cornell-box capture on the M4 Pro / MoltenVK, Release, V-Sync-off setup fell from 147 ms to 82 ms. Picking code for this article, Claude found one more leak in the same walk: a guard that pushed every child box onto the stack, hit or not. With it fixed, the same captures on the finished kernel went from 68 to 58 ms and from 85 to 72 ms, the image unchanged bit for bit.

![The 720p, 50% render-scale plus FSR benchmark before and after the kernel change](16-benchmark-720p-before-vs-after-3.4j.png)

*Separate benchmark to 4,096 samples: 1280×720 output, 50% render scale, FSR, six bounces, M4 Pro/MoltenVK Release, V-Sync off. The run went from 48 seconds (85 FPS, 11.4 ms) to 28 seconds (148 FPS, 6.4 ms).*

## GGX, then two ways to find the light

A rough metal is a collection of tiny mirrors tilted around the surface normal. I wrote the GGX distribution for how those microfacets point, Smith's masking term for which facets are visible, and Schlick's approximation for how much each facet reflects. The perceptual roughness is squared before it becomes GGX's width, matching Blender's scale. Sampling a microfacet gives a reflected ray; its weight simplifies because the distribution terms cancel between the BSDF and the sampling density.

```hlsl
float GgxD(float NdotH, float alpha)
{
    float value = alpha * alpha;
    value = NdotH * (value - 1.0f);
    value = NdotH * value + 1.0f;
    value = g_PI  * (value * value);
    value = alpha / value;
    value = alpha * value;
    return value;
}

float SmithG1(float NdotX, float alpha)
{
    float value = NdotX * (1.0f + alpha);
    value = NdotX * (1.0f - alpha) * value;
    value = NdotX + sqrt(alpha * alpha + value);
    value = max(value, 1e-6f);
    value = 2.0f * NdotX / value;
    return value;
}

float3 SchlickF(float3 F0, float VdotH)
{
    float3 value = 1.0f - F0;
    value = value * pow(saturate(1.0f - VdotH), 5);
    value = value + F0;
    return value;
}
```

The furnace test makes that math visible: put white spheres in a uniformly white sky, and a surface reflecting all the light it receives should disappear into the sky. It caught a bug outside the BRDF. A sphere normal was computed from the hit position before that position had been written, so the mirror was dark grey. After fixing the hit record, the mirror vanished into the white background and rougher metal darkened as single-scattering GGX loses energy between microfacets. Kulla and Conty describe the missing inter-facet energy that multiple-scattering compensation would restore. The gold facets also came closer to Blender's.

![GGX metal after the furnace test passes](19-furnace-ggx-passes.png)

A path that samples the light and a path that samples the material solve opposite problems. Directly sampling the light finds a small sun when a rough surface would almost never hit its tiny disk. Sampling the material's BSDF finds the sharp reflection when a near-mirror would almost never accept a random direction from a large light. Multiple importance sampling (MIS) uses both and weights each contribution with Veach's power heuristic, `p² / (p² + q²)`. The two weights sum to one, so a direction found by both strategies is not counted twice.

```hlsl
float PowerHeuristic(float pA, float pB)
{
    if (pA == 0.0f && pB == 0.0f) return 0.0f;
    return (pA * pA) / (pA * pA + pB * pB);
}

// in RayColor, for a shadow ray towards a light:
if (lightPdf > 0.0f) wL = PowerHeuristic(lightPdf, MaterialPdf(mat, N, V, L));
```

I wrote the material evaluation, its probability density and the power heuristic. Claude completed the remaining `RayColor` wiring when I handed that part over. The sun's warm glow under the gold icosphere changed from scattered fireflies to a smooth highlight. MIS and BSDF-only sampling also converged to the same mean in the Cornell-box check.

![Blender, the earlier GGX result and the MIS result under the gold icosphere](22-mis-blender-ggx-mis.png)

The last step was rough glass. I wrote the reflection and refraction weights from Walter et al.'s microfacet model. Shadow rays now ask about the glass's reflective lobe, while refracted paths keep their own sampling weight. In the M4 Pro, MoltenVK, Release, V-Sync-off comparison at 1920×1080, Gram used 2,048 samples and AgX; the Blender reference used 256 samples and OpenImageDenoise. The sun's highlight on the cone, in linear values, read 0.905 in Gram and 0.956 in Blender; before the glass weight, Gram read 0.246.

![The cone in Blender, after MIS, and after the glass weight](23-glass-cone-blender-mis-glass.png)

The final Cornell comparison keeps the remaining differences visible. The sun still sparkles at the cone's base when it travels through glass, Blender's AgX is more saturated than the minimal fit, single-scattering GGX loses energy at high roughness, and the pane's glow is weaker because shadow rays stop at a partly transparent surface. The broad surfaces are within a few percent of Cycles. In the 1920×1080 comparison set, Blender's references use AgX, 256 samples and OpenImageDenoise. Gram's M4 Pro / MoltenVK Release captures use V-Sync off, 4,096 samples for `random-objects` and 1,024 for the Cornell box, without denoising.

![The final Cornell-box comparison: Blender, the earlier result and the glass result](24-cornell-blender-before-glass-after.png)

### References

- Walter, Marschner, Li and Torrance, “Microfacet Models for Refraction through Rough Surfaces,” EGSR 2007.
- Veach, “Robust Monte Carlo Methods for Light Transport Simulation,” 1997, chapter 9.
- Pharr, Jakob and Humphreys, *Physically Based Rendering*, 4th edition.
- Laine, Karras and Aila, “Megakernels Considered Harmful: Wavefront Path Tracing on GPUs,” HPG 2013.
- Kulla and Conty, “Revisiting Physically Based Shading at Imageworks,” SIGGRAPH 2017 course.
- Benjamin Wrensch, minimal AgX (MIT); Troy Sobotka, AgX.
- Poly Haven, *Autumn Field (Pure Sky)*, CC0.
