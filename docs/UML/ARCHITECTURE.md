# MeshShaderBS - Architecture Documentation

> **Version:** 0.1.0
> **Last Updated:** 2026-01-09

---

## System Overview

MeshShaderBS is a mesh shader graphics application built on Vulkan and SDL3.

### External Dependencies

| Dependency | Purpose |
|------------|---------|
| **SDL3** | Window management, input handling, platform abstraction |
| **Vulkan** | Graphics API with mesh shader support |
| **File System** | Loading meshes, shaders, and textures |

### Component Summary

| Layer | Components | Responsibility |
|-------|------------|----------------|
| **Presentation** | `main.cpp`, `Application` | Entry point, lifecycle management |
| **Core Systems** | `Window`, `Renderer`, `Input`, `Resources` | High-level abstractions |
| **Rendering** | `Device`, `Swapchain`, `Pipeline`, `Commands` | Vulkan object management |
| **Data** | `Mesh`, `Shader`, `Texture`, `Buffer` | GPU resource storage |

---

## Layer Architecture

### Dependency Rules

!!! warning "Layer Dependencies"
    - Upper layers may only depend on **immediately adjacent** lower layers
    - No circular dependencies allowed
    - Platform layer has no internal dependencies

| Layer | Depends On | Never Depends On |
|-------|------------|------------------|
| Presentation | System | Vulkan Abstraction, Platform |
| System | Vulkan Abstraction | Platform |
| Vulkan Abstraction | Platform | — |
| Platform | — | — |

### Layer Details

=== "Presentation Layer"

    **Files:** `main.cpp`, `application.hpp/cpp`

    - Application entry point
    - Main loop orchestration
    - High-level lifecycle management

=== "System Layer"

    **Files:** `window.hpp/cpp`, `renderer.hpp/cpp`, `input.hpp/cpp`, `resources.hpp/cpp`

    - Window creation and events
    - Render coordination
    - Input processing
    - Asset management

=== "Vulkan Abstraction"

    **Files:** `device.hpp/cpp`, `swapchain.hpp/cpp`, `pipeline.hpp/cpp`, `commands.hpp/cpp`

    - Vulkan instance and device setup
    - Swapchain management
    - Graphics pipeline creation
    - Command buffer recording

=== "Platform Layer"

    **External:** SDL3, Vulkan API, OS APIs

    - Direct hardware interaction
    - Platform-specific implementations

---

## Module Dependencies

### Include Hierarchy

| Level | Files | Dependencies |
|-------|-------|--------------|
| **0** (Base) | `logger.hpp`, `error.hpp`, `math_utils.hpp`, `vertex.hpp`, `meshlet.hpp` | None |
| **1** | `mesh.hpp`, `shader_manager.hpp`, `pipeline.hpp` | Level 0 utilities |
| **2** | `window.hpp`, `renderer.hpp` | Level 0-1 |
| **3** | `application.hpp` | Level 2 |
| **4** | `main.cpp` | Level 3 |

---

## Rendering Pipeline

### Traditional vs Mesh Shader Pipeline

| Stage | Traditional Pipeline | Mesh Shader Pipeline |
|-------|---------------------|---------------------|
| **Input** | Vertex Buffer → Input Assembly | Mesh Data Buffer |
| **Programmable** | Vertex Shader → (Tessellation) → (Geometry) | Task Shader → Mesh Shader |
| **Fixed** | Rasterization | Rasterization |
| **Fragment** | Fragment Shader → Blending | Fragment Shader → Blending |
| **Output** | Framebuffer | Framebuffer |

!!! info "Key Difference"
    Mesh shaders replace the entire vertex processing pipeline (vertex, tessellation, geometry stages) with two flexible compute-like stages: **Task** and **Mesh** shaders.

### Mesh Shader Pipeline Stages

| Stage | Input | Processing | Output |
|-------|-------|------------|--------|
| **Task Shader** | Meshlet buffer, camera data | Frustum culling, occlusion culling | Visible meshlet IDs |
| **Mesh Shader** | Meshlet ID, vertex data | Vertex generation, primitive assembly | Vertices + primitives |
| **Rasterizer** | Primitives | Triangle setup, interpolation | Fragments |
| **Fragment Shader** | Interpolated attributes | Shading, texturing | Pixel colors |

### Meshlet Structure

A mesh is divided into **meshlets** - small chunks optimized for mesh shader processing:

```
Meshlet {
    vertex_offset:   uint32    // Start index in vertex buffer
    vertex_count:    uint32    // Number of vertices (max 64)
    triangle_offset: uint32    // Start index in triangle buffer
    triangle_count:  uint32    // Number of triangles (max 126)
    center:          vec3      // Bounding sphere center
    radius:          float     // Bounding sphere radius
}
```

!!! tip "Meshlet Limits"
    - **Max vertices per meshlet:** 64
    - **Max triangles per meshlet:** 126
    - These limits are hardware-defined for optimal occupancy

---

## Data Flow

### Frame Rendering Sequence

```mermaid
sequenceDiagram
    participant App as Application
    participant Ren as Renderer
    participant GPU as GPU

    App->>Ren: beginFrame()
    Ren->>Ren: Wait for previous frame fence
    Ren->>Ren: Acquire swapchain image

    loop For Each Mesh
        App->>Ren: drawMesh(mesh, transform)
        Ren->>Ren: Record draw commands
    end

    App->>Ren: endFrame()
    Ren->>GPU: Submit command buffer
    Ren->>GPU: Present image
```

### Resource Loading Flow

| Step | Location | Action |
|------|----------|--------|
| 1 | File System | Read mesh/shader/texture file |
| 2 | CPU | Parse file, generate meshlets, compile shaders |
| 3 | Staging Buffer | Copy data to CPU-visible GPU memory |
| 4 | Transfer Command | Issue copy command to GPU |
| 5 | Device Buffer | Data now in fast GPU-local memory |

---

## State Management

### Application States

| State | Description | Transitions To |
|-------|-------------|----------------|
| **Uninitialized** | Before `run()` called | Initializing |
| **Initializing** | Creating subsystems | Running, Error |
| **Running** | Main loop active | Paused, Resizing, ShuttingDown |
| **Paused** | Window minimized/unfocused | Running, ShuttingDown |
| **Resizing** | Swapchain recreation | Running, Error |
| **ShuttingDown** | Cleanup in progress | Terminated |
| **Error** | Unrecoverable error | Terminated |

### Renderer States

| State | Description |
|-------|-------------|
| **Ready** | Waiting for frame start |
| **AcquiringImage** | Getting next swapchain image |
| **Recording** | Recording command buffer |
| **Submitting** | Submitting to GPU queue |
| **Presenting** | Presenting to display |

---

## Memory Architecture

### Buffer Types

| Buffer Type | Memory Location | Usage |
|-------------|-----------------|-------|
| **Staging** | CPU-visible (HOST_VISIBLE) | Temporary upload buffer |
| **Uniform** | CPU-visible (HOST_COHERENT) | Per-frame camera/transform data |
| **Vertex** | GPU-local (DEVICE_LOCAL) | Mesh vertex data |
| **Index** | GPU-local (DEVICE_LOCAL) | Mesh index data |
| **Meshlet** | GPU-local (DEVICE_LOCAL) | Meshlet descriptors |
| **Texture** | GPU-local (DEVICE_LOCAL) | Image data |

### Descriptor Set Organization

| Set | Binding | Contents |
|-----|---------|----------|
| **0** (Global) | 0 | Camera uniform buffer |
| **1** (Per-Object) | 0-3 | Vertex, index, meshlet, primitive buffers |
| **2** (Per-Material) | 0+ | Textures, material properties |

---

## Threading Model

!!! note "Current Implementation"
    MeshShaderBS currently uses a **single-threaded** model. Multi-threading is planned for future versions.

### Current Architecture

| Thread | Responsibilities |
|--------|------------------|
| **Main Thread** | Input processing, game logic, command recording, submission |

### Future Architecture (Planned)

| Thread | Responsibilities |
|--------|------------------|
| **Main Thread** | Input, game logic, coordination |
| **Render Thread** | Command recording, presentation |
| **Worker Pool** | Asset loading, mesh processing, shader compilation |

### Synchronization Primitives

| Primitive | Purpose |
|-----------|---------|
| **VkFence** | CPU-GPU synchronization (wait for frame completion) |
| **VkSemaphore (imageAvailable)** | Signal when swapchain image is ready |
| **VkSemaphore (renderFinished)** | Signal when rendering is complete for present |

---

## Key Data Structures

```cpp
struct Vertex {
    vec3 position;
    vec3 normal;
    vec2 texcoord;
};

struct Meshlet {
    uint32_t vertex_offset;
    uint32_t vertex_count;
    uint32_t triangle_offset;
    uint32_t triangle_count;
    vec3 center;
    float radius;
};
```

### Ownership Hierarchy

| Owner | Owns |
|-------|------|
| **Application** | Window, Renderer, ResourceManager |
| **Renderer** | VulkanContext, Swapchain, Pipelines, CommandBuffers |
| **ResourceManager** | Meshes, Textures, ShaderModules |
| **Mesh** | Vertices, Indices, Meshlets, GPU Buffers |

---

*Document generated for MeshShaderBS project planning.*
