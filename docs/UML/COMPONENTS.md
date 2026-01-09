# MeshShaderBS - Component Design Documentation

> **Version:** 0.1.0
> **Last Updated:** 2026-01-09

This document provides detailed design specifications for each component in the MeshShaderBS system.

---

## Application Component

### Overview

The Application component serves as the central orchestrator for the entire system, managing the lifecycle of all subsystems and coordinating the main application loop.

### Class: Application

| Member | Type | Description |
|--------|------|-------------|
| `window` | `Window` | Window management instance |
| `renderer` | `Renderer` | Vulkan renderer instance |
| `input` | `InputHandler` | Input processing |
| `resources` | `ResourceManager` | Asset management |
| `running` | `bool` | Main loop control flag |
| `deltaTime` | `float` | Frame delta time |

**Key Methods:**

| Method | Returns | Description |
|--------|---------|-------------|
| `getInstance()` | `Application&` | Get singleton instance |
| `run()` | `int` | Start application, returns exit code |
| `quit()` | `void` | Request application shutdown |
| `getDeltaTime()` | `float` | Get last frame's delta time |

### Lifecycle

```mermaid
sequenceDiagram
    participant Main as main()
    participant App as Application
    participant Win as Window
    participant Ren as Renderer

    Main->>App: getInstance()
    Main->>App: run()
    App->>Win: Create window
    App->>Ren: Create renderer
    loop Main Loop
        App->>App: processEvents()
        App->>App: update(deltaTime)
        App->>Ren: render()
    end
    App->>Ren: Destroy
    App->>Win: Destroy
    App-->>Main: exit code
```

### Application States

| State | Entry Condition | Exit Condition |
|-------|-----------------|----------------|
| **Uninitialized** | Constructor | `run()` called |
| **Initializing** | `run()` starts | All subsystems ready |
| **Running** | Init complete | Window close or error |
| **Paused** | Window loses focus | Window gains focus |
| **ShuttingDown** | Quit requested | Cleanup complete |

---

## Window Component

### Overview

Encapsulates SDL3 window management with a clean interface for window operations and Vulkan surface creation.

### Class: Window

| Member | Type | Description |
|--------|------|-------------|
| `handle` | `SDL_Window*` | SDL window handle |
| `config` | `WindowConfig` | Window configuration |
| `shouldClose` | `bool` | Close request flag |
| `minimized` | `bool` | Minimized state |

**Key Methods:**

| Method | Returns | Description |
|--------|---------|-------------|
| `pollEvents()` | `bool` | Process SDL events |
| `getSize()` | `pair<uint32,uint32>` | Get window dimensions |
| `createVulkanSurface(instance)` | `VkSurfaceKHR` | Create Vulkan surface |
| `getRequiredExtensions()` | `vector<string>` | Get required Vulkan extensions |

### WindowConfig

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `title` | `string` | "MeshShaderBS" | Window title |
| `width` | `uint32_t` | 1280 | Window width |
| `height` | `uint32_t` | 720 | Window height |
| `fullscreen` | `bool` | false | Fullscreen mode |
| `resizable` | `bool` | true | Allow resizing |
| `highDPI` | `bool` | true | High DPI support |

### Event Handling

| SDL Event | Window Action |
|-----------|---------------|
| `SDL_QUIT` | Set `shouldClose = true` |
| `SDL_WINDOWEVENT_RESIZED` | Update size, notify renderer |
| `SDL_WINDOWEVENT_MINIMIZED` | Set `minimized = true` |
| `SDL_WINDOWEVENT_RESTORED` | Set `minimized = false` |
| `SDL_WINDOWEVENT_FOCUS_GAINED` | Resume rendering |
| `SDL_WINDOWEVENT_FOCUS_LOST` | Pause rendering |

---

## Renderer Component

### Overview

Manages all Vulkan rendering operations including device initialization, swapchain management, and mesh shader pipeline execution.

### Class: Renderer

| Member | Type | Description |
|--------|------|-------------|
| `context` | `VulkanContext` | Vulkan instance/device |
| `swapchain` | `Swapchain` | Swapchain management |
| `pipelines` | `PipelineManager` | Graphics pipelines |
| `frames` | `FrameData[MAX_FRAMES]` | Per-frame resources |
| `currentFrame` | `uint32_t` | Current frame index |

**Key Methods:**

| Method | Returns | Description |
|--------|---------|-------------|
| `beginFrame()` | `bool` | Start frame, acquire image |
| `endFrame()` | `void` | End frame, submit and present |
| `drawMesh(mesh, transform)` | `void` | Record mesh draw commands |
| `onResize(w, h)` | `void` | Handle window resize |

### VulkanContext

| Member | Type | Description |
|--------|------|-------------|
| `instance` | `VkInstance` | Vulkan instance |
| `physicalDevice` | `VkPhysicalDevice` | GPU selection |
| `device` | `VkDevice` | Logical device |
| `graphicsQueue` | `VkQueue` | Graphics command queue |
| `surface` | `VkSurfaceKHR` | Window surface |

### FrameData (Per-Frame Resources)

| Member | Type | Description |
|--------|------|-------------|
| `commandPool` | `VkCommandPool` | Command allocation |
| `commandBuffer` | `VkCommandBuffer` | Draw commands |
| `imageAvailable` | `VkSemaphore` | Image ready signal |
| `renderFinished` | `VkSemaphore` | Render complete signal |
| `inFlight` | `VkFence` | Frame completion fence |

### Initialization Order

| Step | Action | Dependencies |
|------|--------|--------------|
| 1 | Create VkInstance | None |
| 2 | Setup debug messenger | Instance (debug only) |
| 3 | Create surface | Instance, Window |
| 4 | Select physical device | Instance, Surface |
| 5 | Create logical device | Physical device |
| 6 | Get queue handles | Device |
| 7 | Create swapchain | Device, Surface |
| 8 | Create render pass | Device, Swapchain format |
| 9 | Create framebuffers | Render pass, Swapchain |
| 10 | Create pipelines | Render pass, Device |
| 11 | Create command pools | Device, Queue family |
| 12 | Create sync objects | Device |

!!! warning "Mesh Shader Requirement"
    Physical device selection **must** verify `VK_EXT_mesh_shader` support. The application cannot run without mesh shader capability.

---

## Pipeline Component

### Overview

Manages Vulkan graphics pipelines, specifically the mesh shader pipeline configuration.

### Class: PipelineManager

| Method | Returns | Description |
|--------|---------|-------------|
| `createMeshPipeline(config)` | `Pipeline&` | Create mesh shader pipeline |
| `getPipeline(name)` | `Pipeline&` | Retrieve pipeline by name |
| `reloadShaders()` | `void` | Hot-reload all shaders |

### MeshPipelineConfig

| Property | Type | Description |
|----------|------|-------------|
| `taskShader` | `ShaderModule` | Task shader (culling) |
| `meshShader` | `ShaderModule` | Mesh shader (geometry) |
| `fragmentShader` | `ShaderModule` | Fragment shader (shading) |
| `renderPass` | `VkRenderPass` | Target render pass |
| `viewportExtent` | `VkExtent2D` | Viewport dimensions |
| `depthTest` | `bool` | Enable depth testing |
| `cullMode` | `VkCullModeFlags` | Backface culling mode |

### Shader Stages

| Stage | File | Purpose |
|-------|------|---------|
| **Task** | `task.glsl` | Meshlet culling and amplification |
| **Mesh** | `mesh.glsl` | Vertex/primitive generation |
| **Fragment** | `fragment.glsl` | Pixel shading |

**Task Shader Responsibilities:**

- Load meshlet bounding data
- Perform frustum culling
- Perform backface cone culling
- Emit visible meshlets via `EmitMeshTasksEXT()`

**Mesh Shader Responsibilities:**

- Receive meshlet ID from task shader
- Load vertex data for meshlet
- Transform vertices
- Output vertices via `gl_MeshVerticesEXT[]`
- Output primitives via `gl_PrimitiveTriangleIndicesEXT[]`

---

## Mesh Component

### Overview

Handles mesh data storage, meshlet generation, and GPU buffer management.

### Class: Mesh

| Member | Type | Description |
|--------|------|-------------|
| `vertices` | `vector<Vertex>` | Mesh vertices |
| `indices` | `vector<uint32>` | Triangle indices |
| `meshlets` | `vector<Meshlet>` | Meshlet descriptors |
| `meshletVertices` | `vector<uint32>` | Per-meshlet vertex indices |
| `meshletTriangles` | `vector<uint8>` | Per-meshlet local indices |

**Key Methods:**

| Method | Returns | Description |
|--------|---------|-------------|
| `loadFromFile(path)` | `bool` | Load mesh from OBJ/etc |
| `generateMeshlets()` | `void` | Build meshlet structure |
| `uploadToGPU(device)` | `void` | Transfer to GPU memory |
| `getMeshletCount()` | `uint32` | Number of meshlets |

### Vertex Structure

```cpp
struct Vertex {
    vec3 position;   // 12 bytes
    vec3 normal;     // 12 bytes
    vec2 texCoord;   // 8 bytes
    vec4 tangent;    // 16 bytes (optional)
};
```

### Meshlet Structure

```cpp
struct Meshlet {
    uint32_t vertexOffset;     // Start in meshletVertices
    uint32_t triangleOffset;   // Start in meshletTriangles
    uint32_t vertexCount;      // Vertices used (max 64)
    uint32_t triangleCount;    // Triangles (max 126)
    vec3 center;               // Bounding sphere center
    float radius;              // Bounding sphere radius
    vec3 coneAxis;             // Normal cone axis
    float coneCutoff;          // Normal cone cutoff
};
```

### Meshlet Generation Algorithm

| Step | Action |
|------|--------|
| 1 | Initialize empty meshlet |
| 2 | Get next unprocessed triangle |
| 3 | Check if triangle vertices fit in meshlet (max 64 unique) |
| 4 | If fits: add triangle, goto 2 |
| 5 | If full: finalize meshlet, calculate bounds, start new meshlet |
| 6 | Repeat until all triangles processed |

!!! tip "Meshlet Bounds"
    Each meshlet stores a **bounding sphere** and **normal cone** for GPU culling. The task shader uses these to skip invisible meshlets early.

### GPU Buffer Layout

| Buffer | Contents | Memory Type |
|--------|----------|-------------|
| Vertex Buffer | All mesh vertices | DEVICE_LOCAL |
| Meshlet Buffer | Meshlet descriptors | DEVICE_LOCAL |
| Meshlet Vertex Buffer | Per-meshlet vertex indices | DEVICE_LOCAL |
| Meshlet Triangle Buffer | Per-meshlet triangle indices | DEVICE_LOCAL |

---

## Shader Component

### Overview

Manages shader compilation, loading, and optional hot-reloading.

### Class: ShaderManager

| Method | Returns | Description |
|--------|---------|-------------|
| `loadShader(name, stage)` | `ShaderModule&` | Load and compile shader |
| `reloadAll()` | `void` | Recompile all shaders |
| `enableHotReload(enable)` | `void` | Toggle hot-reload |

### ShaderModule

| Member | Type | Description |
|--------|------|-------------|
| `handle` | `VkShaderModule` | Vulkan shader module |
| `stage` | `VkShaderStageFlagBits` | Shader stage type |
| `sourcePath` | `string` | Source file path |
| `entryPoint` | `string` | Entry function name |

### Shader Loading

| File Extension | Action |
|----------------|--------|
| `.spv` | Load pre-compiled SPIR-V directly |
| `.glsl`, `.vert`, `.frag`, `.mesh`, `.task` | Compile with shaderc, then load |

### Mesh Shader Extensions Required

```glsl
#extension GL_EXT_mesh_shader : require
```

**Task Shader Template:**
```glsl
#version 460
#extension GL_EXT_mesh_shader : require

layout(local_size_x = 32) in;

taskPayloadSharedEXT MeshPayload payload;

void main() {
    // Culling logic here
    EmitMeshTasksEXT(visibleCount, 1, 1);
}
```

**Mesh Shader Template:**
```glsl
#version 460
#extension GL_EXT_mesh_shader : require

layout(local_size_x = 32) in;
layout(triangles, max_vertices = 64, max_primitives = 126) out;

taskPayloadSharedEXT MeshPayload payload;

void main() {
    SetMeshOutputsEXT(vertexCount, triangleCount);
    // Vertex and primitive output here
}
```

---

## Utility Components

### Logger

| Level | Usage |
|-------|-------|
| `Trace` | Detailed debugging |
| `Debug` | Development info |
| `Info` | General information |
| `Warning` | Potential issues |
| `Error` | Recoverable errors |
| `Fatal` | Unrecoverable errors |

### Error Handling

| Function | Purpose |
|----------|---------|
| `checkVk(result, msg)` | Throw on Vulkan error |
| `checkSDL(success, msg)` | Throw on SDL error |
| `assert(condition, msg)` | Debug assertion |

---

## Configuration Structures Summary

### ApplicationConfig

| Property | Type | Default |
|----------|------|---------|
| `windowTitle` | `string` | "MeshShaderBS" |
| `windowWidth` | `int` | 1280 |
| `windowHeight` | `int` | 720 |
| `fullscreen` | `bool` | false |
| `vsync` | `bool` | true |
| `validation` | `bool` | true (debug) |
| `logLevel` | `LogLevel` | Info |

### RendererConfig

| Property | Type | Default |
|----------|------|---------|
| `validation` | `bool` | true (debug) |
| `vsync` | `bool` | true |
| `framesInFlight` | `uint32_t` | 2 |
| `preferredPresentMode` | `VkPresentModeKHR` | FIFO |

---

*Document generated for MeshShaderBS project planning.*
