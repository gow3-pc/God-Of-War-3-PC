# God Of War 3 PC 2.2.0 — Native Vulkan Remaster Companion

**God-Of-War-3-PC** (`2.2.0`) ships a lightweight **C11** manifest verifier and Vulkan shader-cache configurator targeting **CUSA01623 / CUSA01715 (`01.02`)** native remaster installations on x64 desktops. Focuses on unlocked 60/120 FPS frame pacing, 16:9 / 21:9 aspect ratios, and DualSense / XInput controller layouts.

<img width="1200" height="628" alt="images1" src="https://github.com/user-attachments/assets/7b18b710-cc03-4ebc-92d9-c4f876876bc2" />
<img width="4480" height="1440" alt="images2" src="https://github.com/user-attachments/assets/9ae1835e-fd7c-4ff7-9821-3d4e4720a513" />

## Remaster Runtime Capabilities

- **Title Build Verification**: Validates CUSA01623 `01.02` directory layout, `PARAM.SFO` metadata headers, and required WAD stream banks before launch.
- **Vulkan Pipeline Cache Sizing**: Allocates persistent SPIR-V shader cache budgets to eliminate camera-cut hitching across Olympus boss encounters.
- **High-Refresh Display Presets**: Generates clean configuration blocks for 1080p, 1440p, and 4K resolutions with optional ultrawide FOV scaling.
<img width="4480" height="1440" alt="images3" src="https://github.com/user-attachments/assets/04530f2d-d962-46c2-b313-2b60a2aea587" />
<img width="1366" height="768" alt="images4" src="https://github.com/user-attachments/assets/c83bee03-8960-46e9-9dba-7be4ae4e0b2f" />

## C11 Preflight Build Guide

Compile the native C11 inspector with GCC, Clang, or MSVC:

```bash
make release
./bin/gow3_preflight --title CUSA01623 --fps 120 --res 2560x1440 --vk-cache-mb 1024
```
<img width="1920" height="1080" alt="images5" src="https://github.com/user-attachments/assets/e9749afe-554c-4aba-b505-86ccdefa615a" />

All checks operate strictly read-only on user-supplied game directories and print JSON telemetry to stdout.

<img width="1920" height="1080" alt="images6" src="https://github.com/user-attachments/assets/899a66be-f29a-4efb-9549-306f3729a34e" />
<img width="1024" height="576" alt="images7" src="https://github.com/user-attachments/assets/2a131790-fd67-401b-850b-56a95dca9885" />
