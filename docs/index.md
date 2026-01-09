# MeshShaderBS

A modern C++23 mesh shader boilerplate/framework using SDL3 and Vulkan.

---

## What is MeshShaderBS?

MeshShaderBS is an educational and experimental project demonstrating **mesh shader rendering pipelines**. Mesh shaders are a modern GPU feature that replaces the traditional vertex/geometry shader pipeline with a more flexible, compute-like approach to geometry processing.

```mermaid
graph LR
    subgraph Traditional
        A[Vertex Buffer] --> B[Vertex Shader]
        B --> C[Geometry Shader]
        C --> D[Rasterizer]
    end

    subgraph Mesh Shader
        E[Mesh Data] --> F[Task Shader]
        F --> G[Mesh Shader]
        G --> H[Rasterizer]
    end

    style F fill:#4CAF50,color:white
    style G fill:#4CAF50,color:white
```

## Features (Planned)

- **SDL3 Integration** - Cross-platform window management and event handling
- **Vulkan 1.3+** - Modern graphics API with mesh shader extension
- **Meshlet Rendering** - Efficient geometry processing via meshlets
- **GPU-Driven Culling** - Frustum and cone culling in task shaders
- **Cross-Platform** - Windows, macOS, and Linux support

## Quick Links

<div class="grid cards" markdown>

- :material-map: **[Planning](PLANNING.md)**

    Project overview, goals, technology stack, and development phases

- :material-sitemap: **[Architecture](UML/ARCHITECTURE.md)**

    System architecture diagrams, data flow, and memory layout

- :material-puzzle: **[Components](UML/COMPONENTS.md)**

    Detailed component design with class diagrams

- :material-road-variant: **[Roadmap](ToDo/ROADMAP.md)**

    Development milestones and task tracking

- :material-file-document: **[Technical Spec](TECHNICAL_SPEC.md)**

    API specifications, data structures, and shader code

</div>

## Requirements

### Hardware

| Vendor | Minimum GPU | Architecture |
|--------|-------------|--------------|
| NVIDIA | RTX 2060 | Turing |
| AMD | RX 6600 | RDNA 2 |
| Intel | Arc A380 | Alchemist |
| Apple | M1 | Apple Silicon |

### Software

| Component | Version |
|-----------|---------|
| Vulkan SDK | 1.3.0+ |
| CMake | 3.20+ |
| C++ Standard | C++23 |

## Building

```bash
# Clone with submodules
git clone --recursive https://github.com/seamusmullan/MeshShaderBS.git
cd MeshShaderBS

# Configure and build
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

## Current Status

!!! info "Development Phase"
    **Phase 1: Foundation** - Project structure and SDL3 integration complete. Working on window management implementation.

## Project Structure

```
MeshShaderBS/
├── docs/                    # Documentation (you are here)
├── src/                     # Source code
│   ├── main.cpp
│   ├── application.cpp/hpp
│   ├── renderer.cpp/hpp
│   ├── window.cpp/hpp
│   └── shaders/
├── submodules/
│   └── SDL/                 # SDL3 library
└── CMakeLists.txt
```

---

<p align="center">
  <strong>MeshShaderBS</strong> - Modern Mesh Shader Graphics
</p>
