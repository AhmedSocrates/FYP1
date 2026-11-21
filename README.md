# Agentic 3D Engine

**Development of an AI-Driven 3D Engine for Procedural World Generation**
Final Year Project — SECJ 3032, Faculty of Computing, UTM
Author: Ahmed Mohamed Khalid Elfaki

A desktop C++17 / OpenGL 3.3 engine in which an LLM (Google Gemini) turns a natural-language prompt into a Python placement script. The engine runs the script through an embedded Python interpreter (pybind11), checks the resulting scene deterministically (AABB collisions, syntax/runtime errors), and feeds structured errors back to the LLM so it can revise its own script — up to 5 times — without human help. Validated scenes export to JSON for Unreal Engine 5.

The thesis objectives (O1–O4) define the core. The research extension (O5, pending supervisor approval) asks a sharper question: **where does an LLM's spatial reasoning fail, and does giving it an explicit world model (a simulator it can query before committing) fix those failures better than after-the-fact error feedback?**

Source documents: FYP1 thesis (A23CS0286), SRS v1.0 (22/05/2026), SDD rev 01 (11/06/2026), STD v1.0 (21/06/2026).

## Status

| Milestone | Target | State |
|---|---|---|
| M0 — Toolchain + first window | 22 Nov 2026 | In progress |
| M1 — Sprint 1: viewport, entities, prompt → Gemini, clear (US01–03) | 6 Dec 2026 | Not started |
| M2 — Sprints 2–4: camera, export, pybind11, AABB, revision loop | 3 Jan 2027 | Not started |
| **M3 — v1.0: all STD tests pass, UE5 import shown** | **10 Jan 2027** | Not started |
| M4 — Evaluation harness + baseline results | 17 Jan 2027 | Not started |
| M5 — World model (L1) + ablations | 31 Jan 2027 | Not started |
| M6 — Final report and demo | 14 Feb 2027 | Not started |

## Build (Windows 10/11)

Prerequisites: Visual Studio 2022 (Desktop C++ workload), CMake ≥ 3.21, Git, vcpkg with `VCPKG_ROOT` set.

```powershell
cmake --preset windows-debug
cmake --build --preset windows-debug
.\build\windows-debug\Debug\agentic3d.exe
```

The LLM key is read from the `GEMINI_API_KEY` environment variable (see `.env.example`). It must never be committed (NFR04).

## Working principles

1. **AI may write the code; I must understand every line and every decision before it is merged.**
2. **Every concept is derived on paper and proven by a test, and I can explain it without notes.**
3. **The core (v1.0) ships before any extension starts.**
4. **Anything outside scope is parked as future work, not put into the code.**
