Virtual shadow maps are a concept that have been mainstreamed by the release of [Unreal Engine 5](https://dev.epicgames.com/documentation/en-us/unreal-engine/virtual-shadow-maps-in-unreal-engine). Essentially, they are regular shadow maps that use virtual memory management. With this, we can make shadow maps as large as we want as long as the paged-in areas sum to less than the amount of physical memory we have.

We have written a complete article detailing an implementation of virtual shadow maps in [GPU Zen 3, Chapter 12: Virtual Shadow Maps](https://gpuzen.blogspot.com/2024/11/gpu-zen-3-cover-and-toc.html). The implementation described in that article has some minor differences from the one in Frogfood, but the core ideas remain the same.

Another write-up can be found [here](https://ktstephano.github.io/rendering/stratusgfx/svsm).

The GPU code for virtual shadow maps can be found in [data/shaders/shadows/vsm/](https://github.com/JuanDiegoMontoya/Frogfood/tree/main/data/shaders/shadows/vsm) and the CPU code can be found in [VirtualShadowMaps.cpp](https://github.com/JuanDiegoMontoya/Frogfood/blob/main/src/techniques/VirtualShadowMaps.cpp).

# Overview

Frogfood's implementation of VSM consists of a series of bookkeeping dispatches followed by a series of cull-and-draws (one for each cascade).

![image](https://github.com/user-attachments/assets/be3128db-aebe-4721-897d-91e0a69c439e)

# Background

We use a 2D array texture of R32_UINT to represent the status of each page in the VSM. If a single shadow map might be 4096x4096 and a page is 128x128, the page status texture only needs to be 32x32. The state contained by each texel is handily defined in a comment:

```cpp
// Each layer indicates whether the page is visible and whether it's dirty in addition to mapping to a physical page
// Bit 0: is this page visible?
// Bit 1: is this page dirty (object within it moved or the light source itself moved)?
// Bit 2: is this page backed (allocated)?
// Bits 3-15: reserved
// Bits 16-31: physical page address from 0 to 2^16-1
```

# Reset Page Visibility

This pass simply sets all pages to not visible.

# Mark Visible Pages

In this pass, each texel in the viewer's depth buffer is analyzed to determine what pages of the VSM need to contain usable depth information. The analysis makes a guess to select a cascade based on the projected size of the shadow texel compared to the size of a pixel on the screen. With a bias of zero, it attempts to match them 1-to-1 (i.e. so each screen pixel corresponds to one shadow texel). While this analysis isn't perfect (it doesn't account for projective distortion at all), it provides pretty good results in practice.

When a page is selected, its status gets updated via `imageAtomicOr` and, if it wasn't already allocated (visible last frame), a request to allocate that page is made.

Since texels in the same spatial region have a high probability of selecting the same page, a waterfall loop with `subgroupBroadcastFirst` and `subgroupElect` is used to minimize the number of atomics issued.

Below is a debug view of the page table for a single cascade while turning the camera rapidly (different cascades can be viewed by changing the layer shown). Black texels represent pages that are not visible, not backed (by a physical page), and not dirty. Magenta texels represent pages that are visible and backed, but not dirty (i.e. they are cached). White texels represent pages that are visible, dirty, and backed (i.e. they need to be rendered this frame).

![image](https://github.com/user-attachments/assets/45e3db9f-d523-4881-8d1c-2b6306c3f480)

# Free Non-Visible Pages

This pass simply iterates over all pages and sets their backed bit to zero if they weren't visible.

# Allocate Pages

Despite what the name may suggest, this pass is actually a very simple single-thread dispatch. The thread iterates over all page allocation requests and for each, scans a buffer of bits indicating whether the corresponding physical page is free.

We had many ideas for optimizing this pass, but discovering that the most naive possible implementation doesn't even register in a profiler, those plans were scrapped.

# Generate Bitmap HZB

We also call this the HPB or Hi-P buffer. It's a simple hierarchical acceleration structure that indicates which regions contain a page that must be rendered to (is visible, backed, and dirty). The reduction is done exactly as one would do with a Hi-Z buffer, except with boolean values instead of depth.
