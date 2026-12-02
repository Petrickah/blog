---
title: "Gram Engine — Episode 3: Triangles, Trees, and a Dark Spot"
date: 2026-12-02T12:00:00+02:00
draft: false
series: ["gram-engine"]
tags: [game-engine, vulkan, hlsl, ray-tracing, bvh, obj-loading, materials, blog-series]
summary: "Episode 3 takes Gram's GPU path tracer from one triangle to a Blender scene, adding an OBJ mesh store, a triangle BVH, a unified material and a camera-matched geometry comparison."
rssTeaser: false
teaser: |
  A triangle used to be just three corners inside a shader. I wanted Gram to load a scene I had made in Blender and show it from the same camera. That meant teaching the path tracer about triangle hits, then meshes, then a tree that could skip thousands of triangles without changing which surface a ray found. The first picture from Blender was not the end of the story. It was the start of a comparison that kept asking whether the mismatch was in my renderer or in the file I had exported.

  The first step was one triangle. I wrote Möller–Trumbore in the compute shader and used the two triangles from the old textured quad to check hit, miss and distance. For a while I moved the triangle by moving three spheres in the Inspector. That trick was enough to test the intersection before the real mesh code existed.

  Then I loaded a Blender scene: eight objects, 3,359 triangles and four materials. I did not want to copy every vertex into a fixed-size component, so I wrote a `MeshStore` for shared geometry and made each object's component hold an index into it. The parser tripped over ordinary OBJ details: faces without texture coordinates, material lines and object groups. Once those matched the exported file, the scene appeared in the Outliner.

  The first ray-tracing baseline, without a triangle BVH, read 54.6 ms and 18 FPS at Release, 640×360, one sample and six bounces on the M4 Pro with MoltenVK. A later matched run began at 61.2 ms and 16.3 FPS, then reached 3.68 ms and 248 FPS with the BVH at the same resolution, sample count and bounce limit.

  The BVH generalized the sphere tree without knowing what each primitive was. It stored a box, a centroid and an index. Then a pair of black triangles appeared on the red sphere, only with SAH on the Mac. The tree was valid and a CPU replica matched six million rays. A GPU view showed the hit disappearing. HLSL 2018 evaluates both sides of a ternary: the triangle and sphere tests both ran, and a missed sphere overwrote the triangle's `out` record with an unwritten value. The driver decided what that value contained. Explicit branches fixed it.

  The file comparison exposed another class of mismatch. Blender's `.mtl` writes transmission as `Tf`; `d` is alpha. Emission strength is already inside `Ke`. A unified material used those values directly, and I squared perceptual roughness to match Blender's GGX scale. The first rounded objects still looked faceted because I had exported them Shade Flat. After a Shade Smooth export, the mesh normals could be interpolated across each triangle. Converting the camera from the `.blend` gave both renders the same view.

  The result is a ray tracer that reads the scene it was meant to compare, with geometry and material response that line up under the Blender camera. Blender's reference is denoised; Gram's capture is not. The lighting and tone curve still change what the final image looks like. [Episode 4 follows that comparison into the light, GGX and MIS](/posts/gram-engine-04-where-the-sun-went-lighting-ggx-and-mis/).
---

Episode 2 ended with a path tracer built around spheres. I wanted it to render a scene from Blender, not just a scene assembled inside the engine. The first step was one triangle. The endpoint was eight Blender objects, loaded from a file and seen from the same camera.

Before the triangle, there was one useful piece of engine plumbing. Our passes had been repeating their descriptor and pipeline setup. `VulkanShaderPass<Params>` moved that common work into one C++ class. The generator writes a table describing each pass, not generated C++ code; the class reads that table to build the layouts, pipeline and buffers. I wrote the template and its storage-buffer support. Claude wrote the generated table and layout plumbing, finished the `Record` path after I asked for help, and moved the other passes onto the shared base. A negative test caught an easy trap: `SphereData` and `MaterialData` were both 32 bytes, so a size-only check allowed one to be uploaded as the other. The buffer now remembers the element type as well as its size.

That gave the triangle a place to live.

## One triangle, then a file

I wrote Möller–Trumbore in the compute shader. It checks three things: a determinant near zero means the ray is parallel to the triangle; two barycentric coordinates say whether the plane crossing lies inside its edges; and the ray distance says whether that hit is in front of the origin and nearer than the closest surface already found. Review caught a units mistake in my first bounds check: barycentric coordinates are not distances, so their range is exactly [0, 1], while the distance uses `tmin` and the current closest-hit limit. The old textured quad already contained two triangles, so it was a convenient test case.

```hlsl
bool HitTriangle(in TriangleData t, in Ray ray, float tmin, float tmax, out HitRecord rec)
{
    g_SphereTests++;

    const float3 edge1  = t.Vertex2 - t.Vertex1;
    const float3 edge2  = t.Vertex3 - t.Vertex1;
    const float3 normal = normalize(cross(edge1, edge2));
    const float3 rayCrossEdge2 = cross(ray.Direction, edge2);
    const float  det = dot(edge1, rayCrossEdge2);
    
    if (abs(det) < 1e-8f) return false; // ray parallel to triangle

    const float invDet = 1.0f / det;

    const float3 s = ray.Origin - t.Vertex1;
    const float  u = invDet * dot(s, rayCrossEdge2);

    if (u < 0.0f || u > 1.0f) return false; // u: how far along edge1; outside [0, 1], the ray passes beside the triangle

    const float3 sCrossEdge1 = cross(s, edge1);
    const float  v = invDet * dot(ray.Direction, sCrossEdge1);

    if (v < 0.0f || u + v > 1.0f) return false; // v: how far along edge2; u + v > 1 is past the third edge

    const float root = invDet * dot(edge2, sCrossEdge1); // the distance along the ray to the triangle's plane
    // ...
    rec.FrontFace     = dot(ray.Direction, normal) < 0.0f;     // the flat normal decides the side: inside or outside
    rec.Normal        = rec.FrontFace ? smooth : -smooth;      // the smooth one is what Scatter bends light around
}
```

For the first editor version, each triangle corner was a sphere with a marker component. Moving a sphere moved the triangle. It was deliberately temporary: I wanted to check the intersection routine before adding a file reader and mesh storage. Review caught the first hit-selection mistake. If the triangle missed but a sphere hit—or the other way around—the first version could return the sky without asking which surface was closer. I changed it to keep the nearest valid hit. I also kept back-face hits: a ray leaving the inside of glass still has to meet a surface.

The real test was a Blender scene. An `.obj` file can contain a lot of vertices, so I did not want to copy every mesh into a fixed-size component. I made a `MeshStore` that owns the shared geometry and a `Mesh` component that points into it by index. The OBJ file numbers vertices across the whole file rather than restarting at each object, so each object's faces can refer to those shared arrays. Each Blender object becomes an entity. The parser reads the file's object groups, faces and material names, then the ray tracer packs the triangles and their material indices for the GPU.

The parser was the part that made me stop and think about C++ strings. I wanted to write that reader myself. It also exposed several small file-format assumptions: reading tokens from the stream instead of the current line stopped the `.mtl` loop at the first `Kd`; a misspelled `mtllib` went unnoticed; and a face such as `5//1`, with no texture coordinate, made `stoi` throw. Once the parser handled the actual Blender export, the eight objects appeared in the Outliner and in the viewport.

The first no-BVH reading after loading the scene was **54.6 ms, or 18 FPS**, at Release, 640×360, one sample per pixel and six bounces on the M4 Pro with MoltenVK.

## A tree that does not know what it contains

The sphere BVH from Wave 2 knew about spheres. I wanted the same structure to handle triangles without spreading templates through the renderer. The version I wrote stores each primitive as a box, a centroid and an index.

```cpp
struct Primitive
{
    AABBBox   Box;
    glm::vec3 Centroid;
    uint32_t  Index;    // where it is in the caller array
};
```

The tree sorts and tests those records; it does not need to know whether an index points to a sphere or a triangle. There is one tree per primitive type, and both live in the same GPU node buffer.

A bounding-volume hierarchy (BVH) groups primitives inside boxes. A ray that misses a box can skip every primitive below it. For each node, I put primitive centroids into eight bins along each axis and tested the planes between them. The surface-area heuristic prices a split by how likely a ray is to enter each child and how many primitives that child will test. If no split costs less than testing the whole node as a leaf, the tree stops there. The traversal checks the nearer child first and tightens the closest-hit distance, which can make the farther box irrelevant. With the tree on or off, the same scene still has to pick the same hit.

In a later matched run at Release, 640×360, one sample and six bounces on the M4 Pro with MoltenVK, the triangle-heavy scene went from **61.2 ms / 16.3 FPS** without the tree to **3.68 ms / 248 FPS** with it. That BVH contained 3,643 nodes and had a depth of 15; its CPU build took about 27 ms in Debug.

![The loaded Blender scene next to its BVH heat map](c0-scene-loaded-and-bvh-heat-map.png)

*Left: the scene loaded, eight objects, 3,359 triangles and four materials, its vertices already in world space. Right: the BVH heat map, the boxes visited and the triangles tested per pixel; a bright pixel is over the chosen display threshold.*

Then two triangles on the red sphere went black. Only the SAH tree on the Mac showed it; the same scene looked fine on the Legion Go S. We suspected thin boxes, coplanar surfaces and Apple's fast math. I tested Midpoint against SAH and ran the scene on the handheld. Those were reasonable checks, but they were not the cause.

Claude built a CPU copy of the tree and its traversal. It checked six million rays against the troublesome sphere and found the same hit as the expected path. Then a temporary GPU view showed where the hit was lost. The answer was HLSL 2018. The shader compiler used that language version for the AMD FSR headers, and its ternary, `&&` and `||` expressions evaluate both sides. My ternary called the triangle test and the sphere test. A missed sphere copied an unwritten `out` record over the triangle hit. What that uninitialized record contained depended on the driver, which explained why the Mac showed the defect and the handheld did not. Replacing the ternary and chained guards with explicit `if` statements fixed the hit.

```hlsl
// Before: HLSL 2018 runs both calls; a missed HitSphere copies an unwritten record over the triangle's hit
const bool hit = triangles ? HitTriangle(Triangles[index], ray, tmin, hitClosest, temp)
                           : HitSphere(Spheres[Params.LargeCount + index], ray, tmin, hitClosest, temp);

// After: only one runs
bool hit;
if (triangles) hit = HitTriangle(Triangles[index], ray, tmin, reach, temp);
else           hit = HitSphere(Spheres[Params.LargeCount + index], ray, tmin, reach, temp);
```

![The dark spot in the render, the heat map and the GPU view, before and after the fix](c1-dark-spot-render-heat-map-gpu-view.png)

*Top: the red sphere in the render, two triangles black, and the same spot white in the heat map, past its threshold of tests. Bottom: the temporary GPU view from a closer camera, green where the tree finds the same hit as testing every triangle, colored where it lost one; before the fix and after.*

## One material, one camera

The parser and the shader needed one material model. I replaced the old material-type switch with the properties the Blender `.mtl` export could carry: albedo, metallic, roughness, transmission, index of refraction and emission. The choice between diffuse, metal and glass is sampled using those values as probabilities. A single ray takes one branch; the average across samples produces the blend, as in Cycles.

The `.mtl` keys mattered. Blender writes transmission as `Tf`, while `d` is the alpha value. It folds emission strength into `Ke`. Those are different properties, and the parser now preserves that difference. `Tf` feeds the transmission path; `d` controls dissolve, so it cannot stand in for refraction. `Ke` is kept as exported, including values above one, because emission is radiance, not a display color. The new model also had to keep the old book scene looking as it had. For that, I converted the old metal fuzz into the new roughness scale instead of changing its appearance with the data migration.

Blender's roughness looked almost mirror-like at `Pr 0.2`, but ours looked matte. Blender's GGX convention squares perceptual roughness before using it. Applying that mapping made the red glass and gold line up much more closely. The first material comparison was still flat-shaded because the `.obj` had been exported with Shade Flat. I re-exported the rounded objects with Shade Smooth and used the file's `vn` normals. The shader blends the three normals using the hit's barycentric weights; the flat face normal still decides which side of the surface the ray hit.

The camera came from the `.blend` too. Blender's scene uses Z-up; the engine uses Y-up. I converted the position from `(x, y, z)` to `(x, z, -y)`, adjusted pitch and yaw, and derived the field of view from Blender's 50 mm focal length on a 36 mm sensor. That let me put the two renders next to each other from the same angle instead of comparing two different compositions.

![Blender's render next to Gram's, from the same camera](c2-blender-vs-gram-same-camera.png)

*Left: Blender (Cycles), denoised with OpenImageDenoise. Right: Gram, smooth shading and the Blender camera, before any lighting work; not denoised. Both cropped from 1920×1080. The comparison is about shape, shading normals, material sharpness and camera, not identical pixels or final lighting.*

From one test triangle, the ray tracer now loads the Blender scene, builds a triangle BVH, and reproduces the geometry and material response from the Blender camera. The first comparison makes the remaining separation visible: geometry and materials are one story; lighting, tone mapping and sampling are another. For that side of the render, see [Episode 4: Where the Sun Went, Lighting, GGX, and MIS](/posts/gram-engine-04-where-the-sun-went-lighting-ggx-and-mis/).

### References

- T. Möller and B. Trumbore, “Fast, Minimum Storage Ray-Triangle Intersection,” 1997.
