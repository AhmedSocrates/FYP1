# Agentic 3D Engine

A lightweight C++17 / OpenGL desktop engine where an AI agent builds 3D scenes
from plain-text prompts, then checks and corrects its own work.

> In active development. The features below describe the planned v1.0.

## How it works

1. You describe a scene, such as "a forest camp with three trees and a campfire".
2. An LLM (Google Gemini) writes a Python script that places the objects.
3. The engine runs the script in a restricted embedded Python environment.
4. It checks the scene for overlapping objects and script errors.
5. Any errors go back to the LLM, which revises its script up to 5 times.
6. The validated scene is exported to JSON for use in Unreal Engine 5.

## Tech stack

C++17, OpenGL 3.3, GLFW, Dear ImGui, pybind11, Google Gemini API, CMake, vcpkg

## Build (Windows 10/11)

You need Visual Studio 2022 with the Desktop C++ workload, CMake 3.21 or later,
Git, and vcpkg with `VCPKG_ROOT` set.

```powershell
cmake --preset windows-debug
cmake --build --preset windows-debug
.\build\windows-debug\Debug\agentic3d.exe
```

## Project structure

| Folder | Contents |
|---|---|
| `src/` | Engine source code |
| `shaders/` | GPU programs |
| `assets/` | Entity definitions |
| `prompts/` | Instructions for the LLM |
| `tests/` | Automated tests |
| `eval/` | Evaluation experiments |
| `tools/` | Helper scripts |
| `third_party/` | External code |

## About

Final Year Project by Ahmed Mohamed Khalid Elfaki, Faculty of Computing,
Universiti Teknologi Malaysia (UTM).
