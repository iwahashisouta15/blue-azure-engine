# Blue Azure Engine

> Blueprint/RFC untuk engine game modular. Implementasi bertahap dan belum merepresentasikan engine produksi AAA.

## Status

Repositori ini berisi spesifikasi awal dan fondasi proyek untuk runtime C++, SDK C#/.NET 8, editor, dokumentasi, serta template.

## Lisensi

Rencana core source adalah Apache-2.0 atau MIT. Model royalti/perusahaan hingga pendapatan tertentu bukan lisensi open-source OSI dan memerlukan lisensi komersial terpisah. Integrasi PlayStation membutuhkan SDK serta persetujuan resmi Sony.

## Struktur awal

- `engine/core` — utilitas core dan scheduler
- `engine/ecs` — ECS awal
- `engine/scene` — node 2D/3D/UI
- `engine/rhi` — antarmuka render hardware
- `engine/scripting` — integrasi .NET/C# dan AzureScript
- `engine/platform` — lapisan platform
- `sdk` — API C# dan template
- `editor` — area editor
- `docs` — dokumentasi
- `tests` — unit dan benchmark

## Build

Persyaratan minimum:

- CMake 3.20+
- C++20 compiler
- .NET 8 SDK untuk SDK/editor

```bash
cmake -S engine -B build
cmake --build build
ctest --test-dir build
``>
