---
title: "Gram Engine"
subtitle: "personal game engine — C++ and Rust, built in the open"
date: 2026-09-17
lastmod: 2026-12-08
weight: 10
featured: true
summary: "A personal C++20 and Rust game engine on Vulkan 1.3: a self-hosting build tool, reloadable Rust gameplay, and a GPU path tracer running in real time on an RTX with hardware ray tracing, OIDN and temporal history."
repo: "https://github.com/Petrickah/gram-engine"
repo_private: false
release_url: "https://github.com/Petrickah/gram-engine/releases/tag/v0.1.0"
release_note: "0.1.0 preview, macOS and Windows"
---

![The cover scene with the optimization work](raytracing-cover-image-optimized.png)

Gram Engine is a personal game engine (C++ and Rust, Vulkan), started from rediscovered passion rather than a portfolio obligation. No deadline, no stress. It is structured in **waves**: each wave produces one working artifact plus a devlog post on this blog.

The name is provisional: Gram, the sword of Sigurd, following the same philosophy as Scimitar → Anvil at Ubisoft. If the engine grows enough, Gram could become Hearth. If not, the name was always fine as a working title.

## Waves

| Wave | When | What it produces | Devlog |
|---|---|---|---|
| **Wave 0** — Gram Build | Sep 7 – Sep 17, 2026 | A self-hosting, pure-Rust build tool for C++ and Rust projects. | ✅ [Episode 0: Gram Build](/posts/gram-engine-00-gram-build/) |
| **Wave 1** — Hello Triangle | Sep 27 – Nov 10, 2026 | A Vulkan 1.3 triangle across three platforms, with an ImGui editor and reloadable Rust gameplay. | ✅ [Episode 1: Hello Triangle](/posts/gram-engine-01-hello-triangle/) |
| **Wave 2** — Ray Tracer | Nov 10 – Nov 26, 2026 | *Ray Tracing in One Weekend* in a Vulkan compute shader; Rust-driven sphere entities; `.pass.ron` shader passes; SAH BVH; GPU profiler; FSR 1. | ✅ [Interlude 1.5: Gram Build on Three Platforms](/posts/gram-engine-01-5-gram-build-three-platforms/) (prepares Wave 2) → [Episode 2: Ray Tracing in One Weekend on the GPU](/posts/gram-engine-02-ray-tracing-in-one-weekend-on-the-gpu/) · [Interlude 2.5: Optimizing for Real Hardware](/posts/gram-engine-02-5-optimizing-for-real-hardware/) |
| **Wave 3** — Triangles | Nov 26 – Nov 30, 2026 | Triangles in the ray tracer; a Blender scene (`.obj`/`.mtl`) loaded as entities; triangle BVH; unified material model; smooth shading and camera from the `.blend`. | ✅ [Episode 3: Triangles, Trees, and a Dark Spot](/posts/gram-engine-03-triangles-trees-and-a-dark-spot/) |
| **Wave 4** — Light and Materials | Dec 1 – Dec 2, 2026 | AgX tone mapping; HDR sky sun as a light; next-event estimation; area lights and a Cornell box; 2× faster kernel; GGX metal and glass with multiple importance sampling. | ✅ [Episode 4: Where the Sun Went, Lighting, GGX, and MIS](/posts/gram-engine-04-where-the-sun-went-lighting-ggx-and-mis/) |
| **Wave 5** — Make It Real Time | Dec 2 – Dec 8, 2026 | Intel Open Image Denoise integrated; a two-level BVH; hardware ray tracing through ray queries, then a ray-tracing pipeline; motion vectors and a temporal history; 33–35 FPS at 1080p, one sample per pixel, on an RTX 5060 Ti. | ✅ [Episode 5: Make It Real Time](/posts/gram-engine-05-make-it-real-time/) |
| **Interlude 5.5** — Realism | — | DLSS Ray Reconstruction measured against OIDN + Temporal; ReSTIR DI; a game-sized scene (Bistro or Sponza). | 🔮 Planned |
| **Wave 6+** | — | Raster pipeline (G-buffer, shadows and lighting), post-processing, asset manager and world serialization. | 🔮 Noted, unscheduled |

A “.5” is an interlude that prepares the next full episode.

## How this is built

I build Gram Engine with Claude Code as a pair programmer. Most commits carry a `Co-Authored-By: Claude` trailer: it marks commits Claude took part in (code, tests, docs, or just making the commit), not how much of the code is Claude's. I usually asked Claude to commit, for fast and concrete descriptions of what the change does, even when it didn't modify any code.

Who did what, by area:

- **[Vulkan renderer](https://github.com/Petrickah/gram-engine/tree/main/GramEngine/src/Gram/Renderer)** — mine, following the Khronos tutorial: instance, devices, surface, swapchain, images, buffers, pipelines, shader loading, the core render pass.
- **[Ray tracer](https://github.com/Petrickah/gram-engine/blob/main/Game/Content/shaders/RayTracer.hlsl)** — the base algorithm is mine, following *Ray Tracing in One Weekend*, with Claude's guidance. The triangle, BVH, GGX and MIS math is mine; Claude investigated the lighting and kernel performance at my request. In Wave 5, I built the BLAS/TLAS, ray-query logic and ray-tracing pipeline (SBT and shaders), plus the denoiser guides, motion vectors, temporal shader and clamp. Claude handled the Vulkan–CUDA/Metal shared-memory paths, pass scaffolding and ordering, the shared scene object and benchmark recording. OIDN 2.5.1 is an integrated library, not something I wrote.
- **C++/Rust interop** — my design; Claude implemented most of it.
- **[Profiler](https://github.com/Petrickah/gram-engine/blob/main/GramEngine/src/Gram/Renderer/VulkanProfiler.cpp)** — the GPU timing is mine; the editor panel is Claude's.
- **[Logging](https://github.com/Petrickah/gram-engine/blob/main/GramEngine/src/Gram/Logging/GramLogger.cpp)** — mine, reviewed by Claude.
- **Gram Build** — mostly Claude's; I wrote the basic Rust.
- **Editor, render targets, benchmarks** — Claude's, under my direction.
- **Documentation** — `docs/` and `CLAUDE.md` are written by Claude, from research on the codebase. I let Claude keep its own memory there.

**How we work:** the design decisions and which features to build are mine; I brainstorm them with Claude, but the final call is mine, and I review every change before it lands. When I'm stuck, Claude either changes the code directly or gives me a snippet and explains how to implement it. On complex tasks Claude works as a tutor, the senior engineer if you prefer.

## How it fits together

**C++ owns the state; Rust owns the gameplay logic.** C++ holds the renderer and the `World`, including entity and component state. Rust gameplay is a stateless, reloadable `cdylib`; its systems move those C++-owned entities through the shared host interface. Render passes are described in `.pass.ron`; `gram` generates the matching C++ and shader definitions, while CMake runs `dxc` to compile HLSL. `gram build` builds Gram, the engine and the game, while `gram deploy` sends the project to configured devices, builds on-device where needed, and launches it.

- **Renderer** — C++20, Vulkan 1.3 and GLFW; HLSL compiles to SPIR-V with `dxc`. Hardware ray tracing uses acceleration structures, ray queries and a separate ray-tracing pipeline. The renderer integrates Intel OIDN 2.5.1 with a temporal history. Vulkan memory is shared with CUDA on Windows and Metal on macOS, avoiding a host-memory round trip. On macOS, MoltenVK is selected over KosmicKrisp.
- **World and gameplay** — C++ owns the `World` and entity/component state; Rust gameplay runs in a stateless, reloadable `cdylib`. Components are described in `.ron` schemas.
- **Editor and dependencies** — ImGui panels and spdlog logging; vcpkg supplies Vulkan, GLFW, GLM, ImGui and stb, while spdlog comes from FetchContent. OIDN 2.5.1 comes from its prebuilt platform package, fetched with FetchContent.
- **Build and deploy** — `gram` has Debug/Release/Final configurations and Apple clang, MSVC, GCC and MinGW toolchains. It generates Xcode and Visual Studio projects; `gram deploy` has been tested with a SteamOS handheld and a Windows device.
- **Platforms tried** — Windows (MSVC/Visual Studio, RTX 5060 Ti): the real-time ray-tracing result is 33–35 FPS at 1080p and one sample per pixel. On macOS (M4 Pro), the Vulkan stack exposes no hardware ray-tracing path; the compute tracer has been disabled at build since 2026-12-08, so the Mac waits for Wave 6's rasterizer. SteamOS (Legion Go S) has also been tried for deployment.

## The unexpected outcome

Wave 0 was supposed to be a build tool for this engine only. It became a general tool: the same `gram` CLI that compiles the Vulkan renderer can build any C++ or Rust project — including my standalone socket-programming practice project (`cpp-socket-chat`), a POSIX IRC chat server that has nothing to do with game development. That wasn't planned; it happened because I kept solving the next real problem instead of staying inside the original scope. A second surprise was `gram deploy`: it builds and launches on the Legion Go S running SteamOS, and was also tested with a Windows device.

→ [Full build series](/series/gram-engine/)
