Frogfood implements various features that I've found useful for debugging. Maybe you'll find them useful as well.

# Shader `assert`

Asserts are an incredibly useful tool for verifying preconditions on the CPU. Why should the GPU be left out of the fun?

This feature uses `GL_EXT_debug_printf` and consists of a few simple macros that wrap `debugPrintfEXT`.

```glsl
#define printf debugPrintfEXT

#ifdef GL_EXT_debug_printf
  #define ASSERT_MSG(x, msg) do { if (!bool(x)) { printf(msg); } } while(false)
  #define ASSERT(x) ASSERT_MSG(x, "Assertion failed!\n")
  #define UNREACHABLE ASSERT_MSG(false, "Unreachable path taken!\n")
#else
  #define ASSERT_MSG(x, msg) (int(0))
  #define ASSERT(x) (int(0))
  #define UNREACHABLE (int(0))
#endif
```

Unlike `assert` in C, it doesn't abort the shader or host program, but printing is useful enough.

# Debug drawing from the GPU

With indirect drawing and a sprinkle of bindless magic, select shapes can be drawn from literally any shader:

```glsl
// World-space AABB
bool TryPushDebugAabb(uint bufferIndex, DebugAabb box);

// Screen-space rect
bool TryPushDebugRect(uint bufferIndex, DebugRect rect);

// World-space line
bool TryPushDebugLine(Buffer lineBuffer, DebugLine line);
```

This feature works by allocating a buffer for each shape containing an indirect draw struct and enough space for thousands of said shape instances. Any time one of the functions is called to push a debug shape, the instance count for that draw is incremented and the arguments are placed into a buffer. The CPU unconditionally issues an indirect draw command using this buffer to source the draw command and the arguments for each instance.

Drawing meshlet AABBs:

<img src="https://github.com/user-attachments/assets/4c65975d-c4d0-4736-9686-74c55122cade" width=50% height=50%>

Drawing screen-space meshlet bounds (handy for debugging Hi-Z culling):

<img src="https://github.com/user-attachments/assets/64febc1e-333a-4a0c-ac11-e0d31434ca2f" width=50% height=50%>

Drawing all paths traced by a chosen pixel (green: conceptual camera ray):

<img src="https://github.com/user-attachments/assets/05b5de2c-f7ed-4b7e-ad01-d7b2a4f1ad47" width=50% height=50%>

Every single ray for all pixels can be captured at once, resulting in a comical effect:

<img src="https://github.com/user-attachments/assets/26abb920-7a4a-45bc-bf56-cdb411f43f4d" width=50% height=50%>

Despite that, it can be enlightening to discover the odd places that rays can get themselves lodged in.