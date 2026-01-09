cmake_minimum_required(VERSION 3.20)
project(MeshShaderBS VERSION 0.0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Add submodules
add_subdirectory(submodules)

# Add source
add_subdirectory(src)
