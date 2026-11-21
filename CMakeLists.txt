cmake_minimum_required(VERSION 3.21)
project(Agentic3DEngine VERSION 0.1.0 LANGUAGES C CXX)

# SRS 2.6: C++17 or above
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# ---- Dependencies (week 0) ---------------------------------------------
# Resolved through vcpkg manifest mode (vcpkg.json + CMakePresets.json toolchain).
find_package(glfw3 CONFIG REQUIRED)
find_package(glm CONFIG REQUIRED)
find_package(imgui CONFIG REQUIRED)
find_package(OpenGL REQUIRED)

# glad: OpenGL 3.3 Core loader, generated with glad 0.1.x (same generator as
# https://glad.dav1d.de) into third_party/glad — see docs/07-WEEK-00-KICKOFF.md
add_library(glad STATIC third_party/glad/src/glad.c)
target_include_directories(glad PUBLIC third_party/glad/include)

# ---- Added later (see docs/04-ROADMAP.md) ------------------------------
# Week 2 (Sprint 1): find_package(CURL REQUIRED)                 -> CURL::libcurl
#                    find_package(nlohmann_json CONFIG REQUIRED) -> nlohmann_json::nlohmann_json
# Week 4 (Sprint 3): find_package(pybind11 CONFIG REQUIRED)      -> pybind11::embed
# Add each package to vcpkg.json in the same week.

# ---- Application ------------------------------------------------------
add_executable(agentic3d
  src/main.cpp
  src/core/Engine.cpp   # LEGACY (pre-v1.0): replaced in walkthrough 001
)

# Includes are written relative to src/, e.g. #include "core/Engine.hpp"
target_include_directories(agentic3d PRIVATE ${CMAKE_SOURCE_DIR}/src)

# OpenGL::GL is linked explicitly because the legacy Engine.cpp calls GL 1.x
# functions (glBegin, glPushMatrix) directly. Once walkthrough 001 moves to
# glad + a 3.3 core context, all GL calls go through glad instead.
target_link_libraries(agentic3d PRIVATE glad glfw glm::glm imgui::imgui OpenGL::GL)

if(MSVC)
  target_compile_options(agentic3d PRIVATE /W4 /permissive-)
else()
  target_compile_options(agentic3d PRIVATE -Wall -Wextra -Wpedantic)
endif()

# ---- Tests ------------------------------------------------------------
option(A3D_BUILD_TESTS "Build unit tests" ON)
if(A3D_BUILD_TESTS AND EXISTS ${CMAKE_SOURCE_DIR}/tests/CMakeLists.txt)
  enable_testing()
  add_subdirectory(tests)
endif()
