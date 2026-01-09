# MeshShaderBS - Development Roadmap

> **Version:** 0.1.0
> **Last Updated:** 2026-01-09

This document outlines the detailed development roadmap, milestones, and task breakdown for the MeshShaderBS project.

---

## Roadmap Overview

### Phase Summary

| Phase | Focus Area | Effort % |
|-------|-----------|----------|
| Phase 1 | Foundation | 15% |
| Phase 2 | Vulkan Basics | 25% |
| Phase 3 | Mesh Shaders | 30% |
| Phase 4 | Features | 20% |
| Phase 5 | Polish | 10% |

---

## Phase 1: Foundation

### Overview

Establish the project infrastructure, build system, and basic window management.

### Milestone 0.1: Project Setup

**Flow:** Create Repository → CMake Setup → SDL3 Submodule → Build System Works

#### Tasks

| ID | Task | Status | Priority | Notes |
|----|------|--------|----------|-------|
| P1-001 | Initialize git repository | Done | High | Already complete |
| P1-002 | Create directory structure | Done | High | src/, docs/, submodules/ |
| P1-003 | Set up root CMakeLists.txt | Done | High | C++23, export compile commands |
| P1-004 | Add SDL3 as git submodule | Done | High | release-3.4.0 branch |
| P1-005 | Configure submodules CMakeLists.txt | Done | Medium | Build SDL3 as dependency |
| P1-006 | Configure src CMakeLists.txt | Done | Medium | Link SDL3::SDL3 |
| P1-007 | Verify build on all platforms | Todo | Medium | Windows, macOS, Linux |
| P1-008 | Set up .gitignore | Done | Low | Ignore build/ directory |

#### Deliverables Checklist

- [x] Repository initialized
- [x] CMake builds successfully
- [x] SDL3 linked properly
- [ ] CI/CD pipeline configured
- [ ] Build tested on all target platforms

---

### Milestone 0.2: Window System

**Flow:** WindowConfig → Window Class → SDL3 Init → Window Creation → Event Loop → Clean Shutdown

#### Tasks

| ID | Task | Status | Priority | Dependencies |
|----|------|--------|----------|--------------|
| P1-009 | Create WindowConfig struct | Todo | High | - |
| P1-010 | Implement Window constructor | Todo | High | P1-009 |
| P1-011 | Initialize SDL3 subsystems | Todo | High | P1-010 |
| P1-012 | Create SDL3 window | Todo | High | P1-011 |
| P1-013 | Implement event polling | Todo | High | P1-012 |
| P1-014 | Handle window close event | Todo | High | P1-013 |
| P1-015 | Handle window resize event | Todo | Medium | P1-013 |
| P1-016 | Implement fullscreen toggle | Todo | Low | P1-012 |
| P1-017 | Clean SDL3 shutdown | Todo | High | P1-012 |
| P1-018 | Add basic logging | Todo | Medium | - |

#### Deliverables Checklist

- [ ] Window opens with specified dimensions
- [ ] Window title displays correctly
- [ ] Window can be closed via X button
- [ ] ESC key closes application
- [ ] Window resize events handled
- [ ] No memory leaks on shutdown

---

## Phase 2: Vulkan Basics

### Overview

Initialize Vulkan, set up rendering infrastructure, and render a basic triangle using the traditional pipeline.

### Milestone 0.3: Vulkan Initialization

**Flow:** Create VkInstance → Setup Debug Messenger → Create Surface → Select Physical Device → Check Mesh Shader Support → Create Logical Device → Get Queue Handles → Vulkan Ready

!!! warning "Critical Check"
    Physical device selection **must** verify `VK_EXT_mesh_shader` support. The application cannot run without mesh shader capability.

#### Tasks

| ID | Task | Status | Priority | Dependencies |
|----|------|--------|----------|--------------|
| P2-001 | Create VulkanContext class | Todo | High | P1-017 |
| P2-002 | Enumerate instance extensions | Todo | High | P2-001 |
| P2-003 | Create VkInstance | Todo | High | P2-002 |
| P2-004 | Setup validation layers (debug) | Todo | Medium | P2-003 |
| P2-005 | Create debug messenger | Todo | Medium | P2-004 |
| P2-006 | Create Vulkan surface via SDL3 | Todo | High | P2-003, P1-012 |
| P2-007 | Enumerate physical devices | Todo | High | P2-006 |
| P2-008 | Check mesh shader extension | Todo | High | P2-007 |
| P2-009 | Rate and select physical device | Todo | High | P2-008 |
| P2-010 | Find queue families | Todo | High | P2-009 |
| P2-011 | Create logical device | Todo | High | P2-010 |
| P2-012 | Get graphics queue handle | Todo | High | P2-011 |
| P2-013 | Get present queue handle | Todo | High | P2-011 |

#### Device Selection Criteria

| Criterion | Points | Required |
|-----------|--------|----------|
| Discrete GPU | +1000 | No |
| VK_EXT_mesh_shader | +500 | **Yes** |
| Graphics Queue | - | **Yes** |
| Present Queue | - | **Yes** |
| VRAM Size | +1 per GB | No |

---

### Milestone 0.4: First Triangle

**Flow:** Swapchain Setup → Render Pass → Pipeline → Rendering

#### Swapchain Setup
1. Query Surface Capabilities
2. Choose Format/Present Mode
3. Create Swapchain
4. Get Swapchain Images
5. Create Image Views

#### Pipeline Setup
1. Compile Shaders
2. Create Pipeline Layout
3. Configure Pipeline State
4. Create Graphics Pipeline

#### Tasks

| ID | Task | Status | Priority | Dependencies |
|----|------|--------|----------|--------------|
| P2-014 | Create Swapchain class | Todo | High | P2-013 |
| P2-015 | Query surface capabilities | Todo | High | P2-014 |
| P2-016 | Choose surface format | Todo | High | P2-015 |
| P2-017 | Choose present mode | Todo | High | P2-015 |
| P2-018 | Create swapchain | Todo | High | P2-016, P2-017 |
| P2-019 | Create swapchain image views | Todo | High | P2-018 |
| P2-020 | Create render pass | Todo | High | P2-019 |
| P2-021 | Create framebuffers | Todo | High | P2-020 |
| P2-022 | Create ShaderManager | Todo | High | P2-011 |
| P2-023 | Compile vertex shader | Todo | High | P2-022 |
| P2-024 | Compile fragment shader | Todo | High | P2-022 |
| P2-025 | Create pipeline layout | Todo | High | P2-011 |
| P2-026 | Create graphics pipeline | Todo | High | P2-023, P2-024, P2-025 |
| P2-027 | Create command pool | Todo | High | P2-011 |
| P2-028 | Allocate command buffers | Todo | High | P2-027 |
| P2-029 | Create semaphores | Todo | High | P2-011 |
| P2-030 | Create fences | Todo | High | P2-011 |
| P2-031 | Implement render loop | Todo | High | All above |
| P2-032 | Handle swapchain recreation | Todo | Medium | P2-031 |

#### Deliverables Checklist

- [ ] Swapchain created and presenting
- [ ] Render pass configured correctly
- [ ] Vertex and fragment shaders compile
- [ ] Graphics pipeline created
- [ ] Triangle renders on screen
- [ ] Window resize handled properly

---

## Phase 3: Mesh Shaders

### Overview

Implement the mesh shader pipeline and meshlet-based rendering.

### Milestone 0.5: Mesh Shader Pipeline

#### Tasks

| ID | Task | Status | Priority | Dependencies |
|----|------|--------|----------|--------------|
| P3-001 | Enable mesh shader extension | Todo | High | P2-011 |
| P3-002 | Query mesh shader properties | Todo | High | P3-001 |
| P3-003 | Write basic task shader | Todo | High | P3-002 |
| P3-004 | Write basic mesh shader | Todo | High | P3-002 |
| P3-005 | Set up GLSL compilation for mesh shaders | Todo | High | P2-022 |
| P3-006 | Create mesh shader pipeline layout | Todo | High | P3-005 |
| P3-007 | Create mesh shader pipeline | Todo | High | P3-003, P3-004, P3-006 |
| P3-008 | Test with hardcoded triangle | Todo | High | P3-007 |

#### Mesh Shader Properties to Query

| Property | Description |
|----------|-------------|
| `maxMeshOutputVertices` | Maximum vertices per meshlet (typically 64) |
| `maxMeshOutputPrimitives` | Maximum triangles per meshlet (typically 126) |
| `maxTaskWorkGroupInvocations` | Thread count for task shader |
| `maxMeshWorkGroupInvocations` | Thread count for mesh shader |

---

### Milestone 0.6: Meshlet Rendering

#### Meshlet Generation Flow
1. Load Mesh Data
2. Generate Meshlets (max 64 verts, 126 tris each)
3. Calculate Bounding Spheres
4. Create GPU Buffers
5. Upload to Device Memory

#### Tasks

| ID | Task | Status | Priority | Dependencies |
|----|------|--------|----------|--------------|
| P3-009 | Define Meshlet struct | Todo | High | P3-008 |
| P3-010 | Define Vertex struct | Todo | High | P3-009 |
| P3-011 | Implement meshlet generation | Todo | High | P3-009, P3-010 |
| P3-012 | Calculate meshlet bounding spheres | Todo | Medium | P3-011 |
| P3-013 | Create vertex buffer | Todo | High | P3-010 |
| P3-014 | Create meshlet buffer | Todo | High | P3-011 |
| P3-015 | Create meshlet vertex index buffer | Todo | High | P3-011 |
| P3-016 | Create meshlet primitive index buffer | Todo | High | P3-011 |
| P3-017 | Implement GPU buffer upload | Todo | High | P3-013 - P3-016 |
| P3-018 | Create descriptor set layout | Todo | High | P3-017 |
| P3-019 | Create descriptor pool | Todo | High | P3-018 |
| P3-020 | Allocate and write descriptors | Todo | High | P3-019 |
| P3-021 | Update mesh shader to read buffers | Todo | High | P3-020 |
| P3-022 | Implement draw call | Todo | High | P3-021 |
| P3-023 | Test with simple mesh | Todo | High | P3-022 |

#### Deliverables Checklist

- [ ] Meshlet structure defined
- [ ] Meshlet generation working
- [ ] All buffers created and uploaded
- [ ] Descriptors bound correctly
- [ ] Simple mesh renders with meshlets
- [ ] Performance comparable to traditional

---

## Phase 4: Features

### Overview

Add essential graphics features to make the application interactive and useful.

### Milestone 0.7: Core Features

#### Tasks

| ID | Task | Status | Priority | Dependencies |
|----|------|--------|----------|--------------|
| P4-001 | Create Mesh class | Todo | High | P3-023 |
| P4-002 | Implement OBJ parser | Todo | High | P4-001 |
| P4-003 | Implement glTF loader | Todo | Medium | P4-001 |
| P4-004 | Create Camera class | Todo | High | P3-023 |
| P4-005 | Implement FPS camera mode | Todo | High | P4-004 |
| P4-006 | Implement orbit camera mode | Todo | Medium | P4-004 |
| P4-007 | Create uniform buffer for camera | Todo | High | P4-004 |
| P4-008 | Handle keyboard input | Todo | High | P1-013 |
| P4-009 | Handle mouse input | Todo | High | P1-013 |
| P4-010 | Create Material struct | Todo | Medium | P3-023 |
| P4-011 | Implement texture loading | Todo | Medium | P4-010 |
| P4-012 | Bind textures in shaders | Todo | Medium | P4-011 |

---

### Milestone 0.8: Advanced Features

#### Tasks

| ID | Task | Status | Priority | Dependencies |
|----|------|--------|----------|--------------|
| P4-013 | Extract frustum planes from camera | Todo | High | P4-007 |
| P4-014 | Pass frustum to task shader | Todo | High | P4-013 |
| P4-015 | Implement frustum culling in task shader | Todo | High | P4-014 |
| P4-016 | Implement cone culling in task shader | Todo | Medium | P4-015 |
| P4-017 | Add GPU culling statistics | Todo | Low | P4-015 |
| P4-018 | Research HZB occlusion culling | Todo | Low | P4-015 |
| P4-019 | Implement LOD meshlet groups | Todo | Low | P3-023 |
| P4-020 | Implement LOD selection | Todo | Low | P4-019 |

---

## Phase 5: Polish

### Overview

Optimize performance, complete documentation, and prepare for release.

### Milestone 0.9: Optimization

#### Tasks

| ID | Task | Status | Priority | Dependencies |
|----|------|--------|----------|--------------|
| P5-001 | Add GPU timestamp queries | Todo | High | P4-020 |
| P5-002 | Create performance overlay | Todo | Medium | P5-001 |
| P5-003 | Profile and identify bottlenecks | Todo | High | P5-002 |
| P5-004 | Optimize memory allocations | Todo | Medium | P5-003 |
| P5-005 | Optimize shader occupancy | Todo | Medium | P5-003 |
| P5-006 | Compare with traditional pipeline | Todo | High | P5-003 |

---

### Milestone 1.0: Release

#### Tasks

| ID | Task | Status | Priority | Dependencies |
|----|------|--------|----------|--------------|
| P5-007 | Write API documentation | Todo | High | P5-006 |
| P5-008 | Create getting started guide | Todo | High | P5-007 |
| P5-009 | Create mesh shader tutorial | Todo | High | P5-007 |
| P5-010 | Build example: rotating cube | Todo | Medium | P5-009 |
| P5-011 | Build example: mesh LOD | Todo | Medium | P5-009 |
| P5-012 | Build example: culling demo | Todo | Medium | P5-009 |
| P5-013 | Write unit tests | Todo | Medium | P5-006 |
| P5-014 | Test on Windows | Todo | High | P5-013 |
| P5-015 | Test on macOS | Todo | High | P5-013 |
| P5-016 | Test on Linux | Todo | High | P5-013 |
| P5-017 | Create release tag | Todo | High | P5-016 |
| P5-018 | Write release notes | Todo | High | P5-017 |

---

## Task Tracking

### Task Status Legend

| Status | Color | Description |
|--------|-------|-------------|
| Todo | Gray | Not started |
| In Progress | Blue | Currently working |
| In Review | Orange | Awaiting review |
| Done | Green | Completed |
| Blocked | Red | Waiting on dependency |

### Task Summary by Phase

| Phase | Total Tasks | Done | In Progress | Todo | Blocked |
|-------|-------------|------|-------------|------|---------|
| Phase 1 | 18 | 8 | 0 | 10 | 0 |
| Phase 2 | 32 | 0 | 0 | 32 | 0 |
| Phase 3 | 23 | 0 | 0 | 23 | 0 |
| Phase 4 | 20 | 0 | 0 | 20 | 0 |
| Phase 5 | 18 | 0 | 0 | 18 | 0 |
| **Total** | **111** | **8** | **0** | **103** | **0** |

---

## Dependencies

### External Dependencies

**Required:**
- SDL3 3.4.0+
- Vulkan 1.3+
- SPIR-V Tools

**Build Tools:**
- CMake 3.20+
- C++23 Compiler

**Optional:**
- GLM Math Library
- shaderc Compiler
- Vulkan Memory Allocator (VMA)

### Dependency Versions

| Dependency | Minimum Version | Recommended | Status |
|------------|-----------------|-------------|--------|
| SDL3 | 3.4.0 | 3.4.0+ | Added |
| Vulkan SDK | 1.3.0 | 1.3.250+ | Required |
| CMake | 3.20 | 3.25+ | Available |
| GCC | 13.0 | 14.0+ | For C++23 |
| Clang | 16.0 | 17.0+ | For C++23 |
| MSVC | 19.36 | 19.38+ | For C++23 |

### Hardware Dependencies

| Vendor | Minimum GPU | Architecture |
|--------|-------------|--------------|
| NVIDIA | RTX 20xx, 30xx, 40xx | Turing+ |
| AMD | RX 6xxx, 7xxx | RDNA 2+ |
| Intel | Arc | Alchemist+ |
| Apple | M1/M2/M3 | Via MoltenVK |

!!! note "Extension Required"
    All GPUs must support `VK_EXT_mesh_shader` extension.

---

## Appendix: Quick Reference

### Key Files to Create

```
src/
├── main.cpp              [Exists - needs update]
├── main.hpp              [Exists - empty]
├── application.cpp       [Exists - empty]
├── application.hpp       [Exists - empty]
├── window.cpp            [Exists - empty]
├── window.hpp            [Exists - empty]
├── renderer.cpp          [Exists - empty]
├── renderer.hpp          [Exists - empty]
├── vulkan/
│   ├── context.hpp       [Create]
│   ├── context.cpp       [Create]
│   ├── swapchain.hpp     [Create]
│   ├── swapchain.cpp     [Create]
│   ├── pipeline.hpp      [Create]
│   └── pipeline.cpp      [Create]
├── mesh/
│   ├── mesh.hpp          [Create]
│   ├── mesh.cpp          [Create]
│   ├── meshlet.hpp       [Create]
│   └── vertex.hpp        [Create]
├── shaders/
│   ├── basic.vert        [Create]
│   ├── basic.frag        [Create]
│   ├── mesh.task         [Create]
│   ├── mesh.mesh         [Create]
│   └── mesh.frag         [Create]
└── util/
    ├── logger.hpp        [Create]
    └── error.hpp         [Create]
```

---

*Document generated for MeshShaderBS project planning.*
