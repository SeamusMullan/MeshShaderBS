# MeshShaderBS

A modern C++23 mesh shader boilerplate/framework using SDL3 and Vulkan.

## Overview

MeshShaderBS is an educational and experimental project demonstrating mesh shader rendering pipelines. Mesh shaders are a modern GPU feature that replaces the traditional vertex/geometry shader pipeline with a more flexible, compute-like approach to geometry processing.

## Features (Planned)

- SDL3 window management and event handling
- Vulkan 1.3+ rendering with mesh shader extension
- Meshlet-based geometry processing
- GPU-driven frustum and cone culling
- Cross-platform support (Windows, macOS, Linux)

## Requirements

### Hardware
- GPU with mesh shader support:
  - NVIDIA Turing (RTX 20xx) or newer
  - AMD RDNA 2 (RX 6xxx) or newer
  - Intel Arc (Alchemist) or newer
  - Apple Silicon (M1/M2/M3) via MoltenVK

### Software
- CMake 3.20+
- C++23 compatible compiler
- Vulkan SDK 1.3+
- SDL3 (included as submodule)

## Building

```bash
# Clone with submodules
git clone --recursive https://github.com/yourusername/MeshShaderBS.git
cd MeshShaderBS

# Configure
cmake -B build -DCMAKE_BUILD_TYPE=Release

# Build
cmake --build build
```

## Project Structure

```
MeshShaderBS/
├── docs/                    # Documentation
│   ├── PLANNING.md         # Project planning and overview
│   ├── TECHNICAL_SPEC.md   # Technical specifications
│   ├── ToDo/
│   │   └── ROADMAP.md      # Development roadmap
│   └── UML/
│       ├── ARCHITECTURE.md # Architecture diagrams
│       └── COMPONENTS.md   # Component design
├── src/                     # Source code
│   ├── main.cpp
│   ├── application.cpp/hpp
│   ├── renderer.cpp/hpp
│   ├── window.cpp/hpp
│   └── shaders/            # GLSL shader source
├── submodules/
│   └── SDL/                # SDL3 library
└── CMakeLists.txt
```

## Documentation

Comprehensive planning documentation is available in the `docs/` directory:

| Document | Description |
|----------|-------------|
| [PLANNING.md](docs/PLANNING.md) | Project overview, goals, and development phases |
| [ARCHITECTURE.md](docs/UML/ARCHITECTURE.md) | System architecture with Mermaid diagrams |
| [COMPONENTS.md](docs/UML/COMPONENTS.md) | Detailed component design |
| [ROADMAP.md](docs/ToDo/ROADMAP.md) | Development milestones and task tracking |
| [TECHNICAL_SPEC.md](docs/TECHNICAL_SPEC.md) | Technical specifications and API contracts |

## Current Status

**Phase:** Early Development (Skeleton)

The project structure is in place with SDL3 integrated. Implementation of core components is the next step.

## License

[Add your license here]

## Contributing

[Add contribution guidelines here]
