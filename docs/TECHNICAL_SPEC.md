# MeshShaderBS - Technical Specifications

> **Version:** 0.1.0
> **Last Updated:** 2026-01-09

This document provides detailed technical specifications for the MeshShaderBS project, including API contracts, data formats, and implementation requirements.

---

## System Requirements

### Minimum Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **CPU** | 4 cores, 2.5 GHz | 8 cores, 3.5 GHz |
| **Memory** | 8 GB RAM | 16 GB RAM |
| **GPU** | 4 GB VRAM, Mesh Shader Support | 8+ GB VRAM, RTX 3060 / RX 6700 XT |
| **Storage** | 500 MB | 2 GB (with assets) |

### Supported GPUs

| Vendor | Minimum | Architecture | Driver Version |
|--------|---------|--------------|----------------|
| NVIDIA | RTX 2060 | Turing | 525.60+ |
| AMD | RX 6600 | RDNA 2 | 23.5.1+ |
| Intel | Arc A380 | Alchemist | 31.0.101.4255+ |
| Apple | M1 | Apple Silicon | macOS 14.0+ |

### Software Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| Vulkan SDK | 1.3.0 | 1.3.275+ |
| CMake | 3.20 | 3.28+ |
| C++ Compiler | C++23 support | GCC 14 / Clang 18 / MSVC 19.38 |
| SDL3 | 3.4.0 | Latest release |

---

## Build Configuration

### CMake Configuration

```cmake
# Minimum CMake version for C++23 module support
cmake_minimum_required(VERSION 3.20)

# Project definition
project(MeshShaderBS
    VERSION 0.0.1
    LANGUAGES CXX
    DESCRIPTION "Mesh Shader Boilerplate"
)

# C++ Standard
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Build types
set(CMAKE_CONFIGURATION_TYPES "Debug;Release;RelWithDebInfo" CACHE STRING "" FORCE)

# Compile options by platform
if(MSVC)
    add_compile_options(/W4 /WX /permissive-)
else()
    add_compile_options(-Wall -Wextra -Wpedantic -Werror)
endif()
```

### Build Targets

| Target | Type | Dependencies |
|--------|------|--------------|
| `MeshShaderBS` | Executable | MeshShaderBS_Core |
| `MeshShaderBS_Core` | Static Library | SDL3::SDL3, Vulkan::Vulkan, glm::glm |
| `MeshShaderBS_Tests` | Test Executable | MeshShaderBS_Core |

### Compiler Flags

| Build Type | Optimization | Debug Info | Defines |
|------------|--------------|------------|---------|
| Debug | -O0 | -g3 | DEBUG, _DEBUG |
| Release | -O3 | None | NDEBUG |
| RelWithDebInfo | -O2 | -g | NDEBUG |

---

## Data Structures

### Vertex Structure

```cpp
struct Vertex {
    glm::vec3 position;   // 12 bytes, offset 0
    glm::vec3 normal;     // 12 bytes, offset 12
    glm::vec2 texCoord;   // 8 bytes,  offset 24
    glm::vec4 tangent;    // 16 bytes, offset 32
};
// Total: 48 bytes, aligned to 16 bytes
```

**Memory Layout:**

| Field | Type | Size | Offset |
|-------|------|------|--------|
| position | vec3 | 12 bytes | 0 |
| normal | vec3 | 12 bytes | 12 |
| texCoord | vec2 | 8 bytes | 24 |
| tangent | vec4 | 16 bytes | 32 |
| **Total** | - | **48 bytes** | - |

### Meshlet Structure

```cpp
struct Meshlet {
    uint32_t vertexOffset;      // 4 bytes, offset 0
    uint32_t triangleOffset;    // 4 bytes, offset 4
    uint32_t vertexCount;       // 4 bytes, offset 8
    uint32_t triangleCount;     // 4 bytes, offset 12
    glm::vec3 center;           // 12 bytes, offset 16
    float radius;               // 4 bytes, offset 28
    glm::vec3 coneAxis;         // 12 bytes, offset 32
    float coneCutoff;           // 4 bytes, offset 44
};
// Total: 48 bytes
```

**Meshlet Memory Layout:**

| Section | Fields | Size |
|---------|--------|------|
| Indices | vertexOffset, triangleOffset, vertexCount, triangleCount | 16 bytes |
| Bounding Sphere | center, radius | 16 bytes |
| Culling Cone | coneAxis, coneCutoff | 16 bytes |
| **Total** | - | **48 bytes** |

### Meshlet Constraints

| Property | Minimum | Maximum | Recommended |
|----------|---------|---------|-------------|
| Vertices per meshlet | 1 | 64 | 64 |
| Triangles per meshlet | 1 | 126 | 124 |
| Meshlet size | - | - | 48 bytes |

### Camera Data Structure

```cpp
struct CameraData {
    glm::mat4 view;           // 64 bytes
    glm::mat4 projection;     // 64 bytes
    glm::mat4 viewProjection; // 64 bytes
    glm::vec4 position;       // 16 bytes (w unused)
    glm::vec4 frustumPlanes[6]; // 96 bytes
};
// Total: 304 bytes
```

### Transform Data Structure

```cpp
struct TransformData {
    glm::mat4 model;          // 64 bytes
    glm::mat4 normalMatrix;   // 64 bytes (inverse transpose of model)
};
// Total: 128 bytes
```

---

## API Specifications

### Application Class Interface

```cpp
class Application {
public:
    // Lifecycle
    static Application& getInstance();
    int run();
    void quit();

    // Accessors
    Window& getWindow();
    Renderer& getRenderer();
    ResourceManager& getResources();
    float getDeltaTime() const;
    double getTotalTime() const;

    // Configuration
    void setTargetFrameRate(uint32_t fps);
    void setVSync(bool enabled);

private:
    Application();
    ~Application();

    bool initialize();
    void shutdown();
    void mainLoop();
};
```

### Window Class Interface

```cpp
class Window {
public:
    explicit Window(const WindowConfig& config);
    ~Window();

    // Non-copyable, movable
    Window(const Window&) = delete;
    Window& operator=(const Window&) = delete;
    Window(Window&&) noexcept;
    Window& operator=(Window&&) noexcept;

    // Event processing
    bool pollEvents();

    // State queries
    [[nodiscard]] bool shouldClose() const;
    [[nodiscard]] bool isMinimized() const;
    [[nodiscard]] bool isFocused() const;
    [[nodiscard]] std::pair<uint32_t, uint32_t> getSize() const;
    [[nodiscard]] std::pair<int, int> getPosition() const;

    // State modification
    void setTitle(std::string_view title);
    void setSize(uint32_t width, uint32_t height);
    void setFullscreen(bool fullscreen);
    void requestClose();

    // Vulkan integration
    [[nodiscard]] SDL_Window* getHandle() const;
    [[nodiscard]] std::vector<const char*> getRequiredExtensions() const;
    VkSurfaceKHR createSurface(VkInstance instance) const;
};
```

### Renderer Class Interface

```cpp
class Renderer {
public:
    explicit Renderer(Window& window);
    ~Renderer();

    // Frame management
    bool beginFrame();
    void endFrame();

    // Drawing
    void drawMesh(const Mesh& mesh, const glm::mat4& transform);
    void drawMeshInstanced(const Mesh& mesh,
                           std::span<const glm::mat4> transforms);

    // State
    void setClearColor(const glm::vec4& color);
    void setWireframe(bool enabled);

    // Synchronization
    void waitIdle();

    // Events
    void onResize(uint32_t width, uint32_t height);

    // Statistics
    [[nodiscard]] FrameStatistics getStatistics() const;
};
```

### Mesh Class Interface

```cpp
class Mesh {
public:
    Mesh();
    ~Mesh();

    // Loading
    bool loadFromFile(const std::filesystem::path& path);
    bool loadFromMemory(std::span<const Vertex> vertices,
                        std::span<const uint32_t> indices);

    // Meshlet operations
    void generateMeshlets();

    // GPU upload
    void uploadToGPU(VkDevice device, VkPhysicalDevice physicalDevice,
                     VkCommandPool commandPool, VkQueue queue);
    void releaseGPUResources();

    // Queries
    [[nodiscard]] uint32_t getMeshletCount() const;
    [[nodiscard]] uint32_t getVertexCount() const;
    [[nodiscard]] uint32_t getTriangleCount() const;
    [[nodiscard]] AABB getBoundingBox() const;

    // Binding
    void bind(VkCommandBuffer commandBuffer) const;
};
```

---

## Shader Specifications

### Task Shader Specification

```glsl
#version 460
#extension GL_EXT_mesh_shader : require

layout(local_size_x = 32) in;

struct TaskPayload {
    uint meshletIndices[32];
    uint meshletCount;
};
taskPayloadSharedEXT TaskPayload payload;

layout(set = 0, binding = 0) uniform CameraUBO {
    mat4 view;
    mat4 projection;
    mat4 viewProjection;
    vec4 position;
    vec4 frustumPlanes[6];
} camera;

layout(set = 1, binding = 0) readonly buffer MeshletBuffer {
    Meshlet meshlets[];
};

layout(push_constant) uniform PushConstants {
    mat4 model;
    uint meshletOffset;
    uint meshletCount;
} pc;

void main() {
    uint tid = gl_LocalInvocationID.x;
    uint meshletIndex = gl_WorkGroupID.x * 32 + tid;

    if (meshletIndex >= pc.meshletCount) return;

    Meshlet m = meshlets[pc.meshletOffset + meshletIndex];

    // Frustum culling
    bool visible = true;
    vec3 center = (pc.model * vec4(m.center, 1.0)).xyz;

    for (int i = 0; i < 6; i++) {
        if (dot(camera.frustumPlanes[i].xyz, center) +
            camera.frustumPlanes[i].w < -m.radius) {
            visible = false;
            break;
        }
    }

    // Cone culling (backface)
    if (visible) {
        vec3 coneAxis = mat3(pc.model) * m.coneAxis;
        vec3 viewDir = normalize(center - camera.position.xyz);
        if (dot(viewDir, coneAxis) > m.coneCutoff) {
            visible = false;
        }
    }

    // Ballot visible meshlets
    uvec4 ballot = subgroupBallot(visible);
    uint visibleCount = subgroupBallotBitCount(ballot);

    if (visible) {
        uint offset = subgroupBallotExclusiveBitCount(ballot);
        payload.meshletIndices[offset] = meshletIndex;
    }

    if (tid == 0) {
        payload.meshletCount = visibleCount;
        EmitMeshTasksEXT(visibleCount, 1, 1);
    }
}
```

### Mesh Shader Specification

```glsl
#version 460
#extension GL_EXT_mesh_shader : require

layout(local_size_x = 32) in;
layout(triangles, max_vertices = 64, max_primitives = 126) out;

struct TaskPayload {
    uint meshletIndices[32];
    uint meshletCount;
};
taskPayloadSharedEXT TaskPayload payload;

layout(location = 0) out VertexOutput {
    vec3 worldPos;
    vec3 normal;
    vec2 texCoord;
} vertexOut[];

layout(set = 1, binding = 0) readonly buffer MeshletBuffer { Meshlet meshlets[]; };
layout(set = 1, binding = 1) readonly buffer VertexBuffer { Vertex vertices[]; };
layout(set = 1, binding = 2) readonly buffer MeshletVertexBuffer { uint meshletVertices[]; };
layout(set = 1, binding = 3) readonly buffer MeshletTriangleBuffer { uint8_t meshletTriangles[]; };

layout(push_constant) uniform PushConstants {
    mat4 model;
    uint meshletOffset;
    uint meshletCount;
} pc;

layout(set = 0, binding = 0) uniform CameraUBO {
    mat4 view;
    mat4 projection;
    mat4 viewProjection;
} camera;

void main() {
    uint tid = gl_LocalInvocationID.x;
    uint meshletIndex = payload.meshletIndices[gl_WorkGroupID.x];

    Meshlet m = meshlets[pc.meshletOffset + meshletIndex];

    SetMeshOutputsEXT(m.vertexCount, m.triangleCount);

    // Output vertices
    for (uint i = tid; i < m.vertexCount; i += 32) {
        uint vertexIndex = meshletVertices[m.vertexOffset + i];
        Vertex v = vertices[vertexIndex];

        vec4 worldPos = pc.model * vec4(v.position, 1.0);
        gl_MeshVerticesEXT[i].gl_Position = camera.viewProjection * worldPos;

        vertexOut[i].worldPos = worldPos.xyz;
        vertexOut[i].normal = mat3(pc.model) * v.normal;
        vertexOut[i].texCoord = v.texCoord;
    }

    // Output primitives
    for (uint i = tid; i < m.triangleCount; i += 32) {
        uint triOffset = m.triangleOffset + i * 3;
        gl_PrimitiveTriangleIndicesEXT[i] = uvec3(
            meshletTriangles[triOffset + 0],
            meshletTriangles[triOffset + 1],
            meshletTriangles[triOffset + 2]
        );
    }
}
```

### Fragment Shader Specification

```glsl
#version 460

layout(location = 0) in VertexInput {
    vec3 worldPos;
    vec3 normal;
    vec2 texCoord;
} fragIn;

layout(location = 0) out vec4 outColor;

layout(set = 2, binding = 0) uniform MaterialUBO {
    vec4 baseColor;
    float metallic;
    float roughness;
} material;

layout(set = 2, binding = 1) uniform sampler2D baseColorTex;

const vec3 lightDir = normalize(vec3(1.0, 1.0, 1.0));
const vec3 lightColor = vec3(1.0);
const vec3 ambient = vec3(0.1);

void main() {
    vec3 N = normalize(fragIn.normal);
    vec3 L = lightDir;

    float NdotL = max(dot(N, L), 0.0);

    vec4 baseColor = material.baseColor * texture(baseColorTex, fragIn.texCoord);
    vec3 diffuse = baseColor.rgb * lightColor * NdotL;

    outColor = vec4(ambient + diffuse, baseColor.a);
}
```

---

## Buffer Layouts

### Descriptor Set Layout

| Set | Binding | Type | Contents | Stage |
|-----|---------|------|----------|-------|
| **0** (Global) | 0 | Uniform Buffer | CameraUBO | Task, Mesh |
| **1** (Mesh) | 0 | Storage Buffer | Meshlets | Task, Mesh |
| **1** (Mesh) | 1 | Storage Buffer | Vertices | Mesh |
| **1** (Mesh) | 2 | Storage Buffer | Meshlet Vertices | Mesh |
| **1** (Mesh) | 3 | Storage Buffer | Meshlet Triangles | Mesh |
| **2** (Material) | 0 | Uniform Buffer | MaterialUBO | Fragment |
| **2** (Material) | 1 | Combined Image Sampler | Base Color | Fragment |
| **2** (Material) | 2 | Combined Image Sampler | Normal Map | Fragment |

### Push Constants Layout

```cpp
struct PushConstants {
    glm::mat4 model;        // 64 bytes, offset 0
    uint32_t meshletOffset; // 4 bytes,  offset 64
    uint32_t meshletCount;  // 4 bytes,  offset 68
    // 8 bytes padding to align to 16 bytes
};
// Total: 80 bytes (within 128 byte limit)
```

### Memory Organization

| Memory Type | Buffers | Purpose |
|-------------|---------|---------|
| **Device Local** | Vertex, Meshlet, Meshlet Vertex, Meshlet Triangle, Textures | Fast GPU access |
| **Host Visible** | Uniform Buffers, Staging Buffers | CPU write access |

**Transfer Flow:**
Staging Buffer → `vkCmdCopyBuffer` → Device Local Buffer

---

## Vulkan Requirements

### Required Extensions

| Extension | Purpose | Required |
|-----------|---------|----------|
| `VK_KHR_swapchain` | Presentation | Yes |
| `VK_EXT_mesh_shader` | Mesh shaders | Yes |
| `VK_KHR_dynamic_rendering` | Simplified render passes | Optional |
| `VK_KHR_synchronization2` | Modern sync primitives | Optional |

### Required Features

```cpp
// VkPhysicalDeviceFeatures
VkPhysicalDeviceFeatures features{};
features.samplerAnisotropy = VK_TRUE;
features.fillModeNonSolid = VK_TRUE;  // For wireframe

// VkPhysicalDeviceMeshShaderFeaturesEXT
VkPhysicalDeviceMeshShaderFeaturesEXT meshFeatures{};
meshFeatures.sType = VK_STRUCTURE_TYPE_PHYSICAL_DEVICE_MESH_SHADER_FEATURES_EXT;
meshFeatures.taskShader = VK_TRUE;
meshFeatures.meshShader = VK_TRUE;

// VkPhysicalDeviceVulkan12Features
VkPhysicalDeviceVulkan12Features vulkan12Features{};
vulkan12Features.sType = VK_STRUCTURE_TYPE_PHYSICAL_DEVICE_VULKAN_1_2_FEATURES;
vulkan12Features.bufferDeviceAddress = VK_TRUE;
vulkan12Features.descriptorIndexing = VK_TRUE;
```

### Queue Requirements

| Queue Type | Flag | Required |
|------------|------|----------|
| Graphics | `VK_QUEUE_GRAPHICS_BIT` | **Yes** |
| Present | Surface support | **Yes** |
| Compute | `VK_QUEUE_COMPUTE_BIT` | Optional |
| Transfer | `VK_QUEUE_TRANSFER_BIT` | Optional |

### Swapchain Configuration

| Property | Value |
|----------|-------|
| Surface Format | `VK_FORMAT_B8G8R8A8_SRGB` preferred |
| Color Space | `VK_COLOR_SPACE_SRGB_NONLINEAR_KHR` |
| Present Mode | `VK_PRESENT_MODE_MAILBOX_KHR` (or FIFO as fallback) |
| Min Image Count | 3 (triple buffering) |
| Image Usage | `VK_IMAGE_USAGE_COLOR_ATTACHMENT_BIT` |
| Composite Alpha | `VK_COMPOSITE_ALPHA_OPAQUE_BIT_KHR` |

---

## Performance Targets

### Frame Time Budget (60 FPS = 16.67ms)

| Component | Budget | Percentage |
|-----------|--------|------------|
| CPU: Input/Logic | 2ms | 12% |
| CPU: Command Recording | 3ms | 18% |
| GPU: Task Shader | 2ms | 12% |
| GPU: Mesh Shader | 4ms | 24% |
| GPU: Fragment Shader | 4ms | 24% |
| Presentation | 1.67ms | 10% |

### Performance Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Frame Time | < 16.67ms | GPU timestamp queries |
| Draw Calls | < 1000 | Frame statistics |
| Triangles/Frame | > 10M | Meshlet counts |
| Meshlet Utilization | > 80% | Visible vs total |
| Memory Usage | < 2GB VRAM | VK memory stats |
| Task Shader Occupancy | > 75% | GPU profiler |
| Mesh Shader Occupancy | > 75% | GPU profiler |

### Benchmark Scenarios

| Scenario | Description | Metrics |
|----------|-------------|---------|
| Scene 1 | Static Mesh, 1M triangles, no culling | Frame time, triangles |
| Scene 2 | Dense Scene, 10M triangles, frustum cull | Frame time, meshlets visible |
| Scene 3 | Complex Scene, 50M triangles, all culling | Frame time, GPU memory |

### Optimization Guidelines

1. **Meshlet Size**: Target 64 vertices, 124 triangles per meshlet
2. **Workgroup Size**: Use 32 threads for both task and mesh shaders
3. **Buffer Alignment**: Align all buffers to 256 bytes
4. **Descriptor Updates**: Batch descriptor writes
5. **Pipeline Barriers**: Minimize pipeline stalls
6. **Memory Allocation**: Use VMA for efficient allocation

---

## Error Codes

### Application Error Codes

| Code | Name | Description |
|------|------|-------------|
| 0 | SUCCESS | No error |
| 1 | ERR_SDL_INIT | SDL initialization failed |
| 2 | ERR_WINDOW_CREATE | Window creation failed |
| 3 | ERR_VULKAN_INIT | Vulkan initialization failed |
| 4 | ERR_NO_DEVICE | No suitable GPU found |
| 5 | ERR_NO_MESH_SHADER | GPU lacks mesh shader support |
| 6 | ERR_SWAPCHAIN | Swapchain creation failed |
| 7 | ERR_PIPELINE | Pipeline creation failed |
| 8 | ERR_SHADER | Shader compilation failed |
| 9 | ERR_OUT_OF_MEMORY | Memory allocation failed |
| 10 | ERR_FILE_NOT_FOUND | Resource file not found |

---

*Document generated for MeshShaderBS project planning.*
