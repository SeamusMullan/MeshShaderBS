# MeshShaderBS - Project Planning Document

> **Version:** 0.0.1
> **Last Updated:** 2026-01-09
> **Status:** Early Development / Skeleton Phase

---

## Project Overview

**MeshShaderBS** (Mesh Shader Boilerplate/Setup) is a modern C++23 graphics application framework designed to demonstrate and utilize **mesh shaders** - a cutting-edge GPU feature that revolutionizes geometry processing pipelines.

### What Are Mesh Shaders?

Mesh shaders represent a paradigm shift in GPU rendering pipelines. Unlike traditional vertex/geometry shader pipelines, mesh shaders provide:

- **Direct control** over meshlet (small mesh chunk) generation
- **Parallel geometry processing** with compute-like flexibility
- **Elimination of bottlenecks** from fixed-function input assembly
- **GPU-driven rendering** capabilities
- **Better culling** at the meshlet level

**Pipeline Comparison:**

| Traditional Pipeline | Mesh Shader Pipeline |
|---------------------|---------------------|
| Vertex Buffer | Mesh Data |
| Input Assembly | (none) |
| Vertex Shader | Task Shader |
| Geometry Shader (optional) | Mesh Shader |
| Rasterizer | Rasterizer |

### Project Purpose

1. **Educational Resource** - Learn mesh shader concepts and implementation
2. **Boilerplate/Template** - Starting point for mesh shader-based applications
3. **Experimentation Platform** - Test advanced rendering techniques
4. **Cross-Platform Foundation** - Build on SDL3 for portability

---

## Vision and Goals

### Primary Vision

Create a clean, well-documented, and extensible mesh shader application that demonstrates modern GPU rendering techniques while maintaining cross-platform compatibility.

### Goals

**Functional Goals:**
- Window Management
- Input Handling
- Mesh Shader Rendering
- Scene Management

**Technical Goals:**
- C++23 Modern Code
- Cross-Platform SDL3
- Vulkan Support
- GPU-Driven Rendering

**Quality Goals:**
- Clean Architecture
- Comprehensive Docs
- Unit Tests
- Performance Metrics

### Success Criteria

| Criterion | Description | Priority |
|-----------|-------------|----------|
| Window Creation | SDL3 window with graphics context | High |
| Basic Rendering | Triangle/quad rendering with mesh shaders | High |
| Mesh Loading | Load and display 3D mesh files | Medium |
| Camera System | First-person/orbit camera controls | Medium |
| Culling | Meshlet-level frustum culling | Medium |
| Cross-Platform | Windows, macOS, Linux support | High |
| Documentation | Comprehensive inline and external docs | High |

---

## Technology Stack

### Core Technologies

| Layer | Component | Technology |
|-------|-----------|------------|
| Application | MeshShaderBS | C++23 |
| Framework | Window, Renderer, Input, Resources | Custom |
| Libraries | Windowing/Events | SDL3 |
| Libraries | Graphics API | Vulkan SDK |
| Libraries | Math | GLM |
| System | OS | Windows/macOS/Linux |
| System | GPU Driver | Vulkan 1.3+ |

### Technology Decisions

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Language | C++23 | Latest standard features, modules support, better constexpr |
| Build System | CMake 3.20+ | Cross-platform, industry standard |
| Windowing | SDL3 | Cross-platform, active development, GPU surface support |
| Graphics API | Vulkan 1.3+ | Mesh shader support via VK_EXT_mesh_shader |
| Math | GLM | Header-only, GLSL-compatible, well-tested |
| Shader Language | GLSL (SPIR-V compiled) | Native Vulkan support |

### GPU Requirements

Mesh shaders require modern GPU hardware:

| Vendor | Minimum | Architecture |
|--------|---------|--------------|
| NVIDIA | RTX 20xx | Turing or newer |
| AMD | RX 6xxx | RDNA 2 or newer |
| Intel | Arc | Alchemist or newer |
| Apple | M1/M2/M3 | Via MoltenVK translation |

---

## High-Level Architecture

### System Components

| Component | Responsibility | Dependencies |
|-----------|----------------|--------------|
| **main.cpp** | Entry point | Application |
| **Application** | Main loop orchestration | Window, Renderer, Input, Resources |
| **Window Manager** | SDL3 window and events | SDL3 |
| **Renderer** | Vulkan rendering | Vulkan, Device, Swapchain, Pipeline |
| **Input Handler** | Keyboard/mouse input | SDL3 |
| **Resource Manager** | Asset loading | Mesh, Texture, Shader, Material |

### Renderer Subcomponents

| Subcomponent | Purpose |
|--------------|---------|
| Vulkan Device | Instance, physical/logical device |
| Swapchain | Presentation images |
| Pipeline Manager | Graphics pipeline creation |
| Command Buffers | Draw command recording |
| Shader Manager | Shader loading/compilation |

---

## Component Breakdown

### Component Dependencies

| File | Depends On |
|------|------------|
| `main.cpp` | `application.hpp` |
| `application.cpp` | `window.hpp`, `renderer.hpp`, `logger.hpp` |
| `window.cpp` | `error.hpp` |
| `renderer.cpp` | `window.hpp`, `math_utils.hpp`, shaders |

### Class Summary

=== "Application"

    **Purpose:** Central orchestration of all subsystems

    - Initialize all subsystems in correct order
    - Run the main application loop
    - Coordinate input, update, and render phases
    - Handle graceful shutdown

=== "Window"

    **Purpose:** SDL3 window management and event handling

    - Create and configure SDL3 window
    - Handle window events (resize, close, focus)
    - Provide Vulkan surface for rendering
    - Manage fullscreen/windowed modes

=== "Renderer"

    **Purpose:** Vulkan rendering with mesh shader pipeline

    - Initialize Vulkan instance and device
    - Manage swapchain and frame synchronization
    - Create and manage mesh shader pipelines
    - Execute draw commands using mesh shaders

=== "Mesh"

    **Purpose:** Mesh data and meshlet management

    - Load mesh data from files
    - Generate meshlets for mesh shader rendering
    - Manage GPU buffers for vertices and meshlets

---

## Development Phases

### Phase Summary

| Phase | Focus | Key Deliverables |
|-------|-------|------------------|
| **1: Foundation** | Project setup, window | CMake builds, SDL3 window opens |
| **2: Vulkan Basics** | Vulkan init, triangle | Device ready, first triangle renders |
| **3: Mesh Shaders** | Mesh pipeline | Mesh shader pipeline working |
| **4: Features** | Loading, camera, culling | Interactive mesh viewer |
| **5: Polish** | Optimization, docs | Release-ready |

### Phase 1: Foundation

**Goal:** Establish project infrastructure and window management

**Tasks:**
- [x] Initialize git repository
- [x] Set up CMake build system
- [x] Add SDL3 as submodule
- [ ] Implement Window class with SDL3
- [ ] Create basic event loop
- [ ] Add logging utility
- [ ] Write unit tests for Window

**Deliverables:**
- Working window that can be opened and closed
- Event handling for window events
- Clean shutdown process

### Phase 2: Basic Vulkan

**Goal:** Initialize Vulkan and render a triangle with traditional pipeline

**Tasks:**
- [ ] Create Vulkan instance with validation layers
- [ ] Select physical device with mesh shader support
- [ ] Create logical device and queues
- [ ] Set up swapchain
- [ ] Create render pass and framebuffers
- [ ] Implement traditional vertex/fragment pipeline
- [ ] Render first triangle

### Phase 3: Mesh Shaders

**Goal:** Implement mesh shader pipeline and basic mesh rendering

**Tasks:**
- [ ] Enable VK_EXT_mesh_shader extension
- [ ] Create task shader (optional amplification)
- [ ] Create mesh shader
- [ ] Set up mesh shader pipeline
- [ ] Generate meshlets from mesh data
- [ ] Render mesh using mesh shaders

### Phase 4: Features

**Goal:** Add essential graphics features

**Tasks:**
- [ ] Implement OBJ/glTF mesh loading
- [ ] Create camera system (FPS + orbit modes)
- [ ] Add uniform buffer management
- [ ] Implement frustum culling in task shader
- [ ] Add meshlet-level culling
- [ ] Basic material system

### Phase 5: Polish

**Goal:** Optimize performance and complete documentation

**Tasks:**
- [ ] Profile and optimize hot paths
- [ ] Add GPU timing queries
- [ ] Complete inline documentation
- [ ] Write tutorials and examples
- [ ] Create demo scenes
- [ ] Performance comparison demos

---

## Milestone Roadmap

| Milestone | Version | Description | Key Criteria |
|-----------|---------|-------------|--------------|
| M0.1 | 0.0.1 | Project Setup | CMake builds, SDL3 links |
| M0.2 | 0.1.0 | Window Ready | Window opens, events work |
| M0.3 | 0.2.0 | Vulkan Init | Device ready, swapchain created |
| M0.4 | 0.3.0 | First Triangle | Traditional pipeline renders |
| M0.5 | 0.4.0 | Mesh Pipeline | Mesh shader pipeline compiles |
| M0.6 | 0.5.0 | Meshlet Demo | Mesh renders via mesh shaders |
| M0.7 | 0.8.0 | Interactive | Camera, loading, culling work |
| M1.0 | 1.0.0 | Release | Documented, tested, examples |

---

## Risk Assessment

### Identified Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| **GPU Compatibility** | High | High | Check hardware support at startup, provide fallback to traditional pipeline |
| **Driver Issues** | Medium | High | Test on multiple drivers, document known issues, use validation layers |
| **Vulkan API Complexity** | Medium | Medium | Start simple, use helper libraries, extensive documentation |
| **Performance Regression** | Medium | Medium | Benchmark regularly, compare with traditional pipeline |
| **Cross-Platform Issues** | Medium | Medium | CI/CD on all platforms, abstract platform-specific code |
| **SDL3 Breaking Changes** | Low | Medium | Pin to stable release, monitor SDL3 updates |

---

## Open Questions

### Technical Decisions Needed

1. **Math Library Choice**
   - GLM (header-only, GLSL-compatible)
   - DirectXMath (Windows-optimized)
   - Custom implementation

2. **Shader Compilation**
   - Runtime compilation with shaderc
   - Offline compilation to SPIR-V
   - Hybrid approach

3. **Memory Management**
   - VMA (Vulkan Memory Allocator)
   - Custom allocator
   - Simple per-resource allocation

4. **Mesh File Formats**
   - OBJ (simple, widely supported)
   - glTF 2.0 (modern, feature-rich)
   - Custom binary format

5. **Task Shader Usage**
   - Always use task + mesh shader pair
   - Optional task shader
   - Direct mesh shader invocation

### Architecture Questions

1. Should the renderer be abstracted to support multiple backends (Vulkan, Metal, D3D12)?
2. What level of scene graph complexity is appropriate?
3. Should we include an ECS (Entity Component System)?
4. How to handle shader hot-reloading in development?

---

## Next Steps

### Immediate Actions

1. **Implement Window class** - First concrete code after skeleton
2. **Add Vulkan initialization** - Core rendering foundation
3. **Create logging system** - Debug support from the start
4. **Set up CI/CD** - Automated builds on all platforms

### Documentation to Create

- [ ] Architecture deep-dive document
- [ ] Vulkan setup guide
- [ ] Mesh shader tutorial
- [ ] API reference
- [ ] Contributing guidelines

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1 | 2026-01-09 | Generated | Initial planning document |

---

*This document is a living artifact and should be updated as the project evolves.*
