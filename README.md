# CarX Drift Racing

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-b45309?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-7c3aed?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0891b2?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-16a34a?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-1d4ed8?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

## Overview

CarX Drift Racing is an open‑source, physics‑driven drifting simulation built on the Unity engine. Designed for both casual enthusiasts and serious developers, the project offers a highly configurable environment where users can experiment with vehicle dynamics, track layouts, and AI behavior. The repository contains the full source code, asset pipelines, and a suite of tools that make it easy to extend the core gameplay, integrate new cars, and fine‑tune the drifting experience.

Whether you are a game developer looking for a solid foundation for a racing title, a physics researcher interested in tire‑slip modeling, or simply a gamer who enjoys the art of controlled over‑steer, CarX Drift Racing provides a clean, modular codebase and thorough documentation to get you up and running quickly.

---

## Key Features

- **Realistic Tire Physics** – Implements a custom tire model that captures lateral slip, longitudinal force, and camber effects, delivering authentic drift behavior.
- **Modular Vehicle System** – Separate components for chassis, drivetrain, suspension, and aerodynamics allow developers to swap or modify parts without touching core logic.
- **Dynamic Track Builder** – A built‑in editor lets you design custom tracks using spline‑based curves, elevation changes, and surface type definitions (asphalt, concrete, wet, etc.).
- **AI‑Driven Opponents** – Configurable AI agents use a state machine and PID controllers to follow racing lines, execute drift initiations, and adapt to player actions.
- **Extensible UI** – The HUD, menus, and telemetry panels are built with Unity’s UI Toolkit, making it straightforward to add new widgets or re‑skin the interface.
- **Cross‑Platform Compatibility** – Tested on Windows, macOS, and Linux; the project can also be exported to consoles and mobile devices with minimal adjustments.
- **Comprehensive Test Suite** – Unit tests for physics calculations, integration tests for scene loading, and performance benchmarks ensure stability across updates.
- **Open Asset Pipeline** – All 3‑D models, textures, and audio assets are stored in a version‑controlled, non‑proprietary format, enabling easy collaboration and automated build processes.
- **Documentation & Samples** – Detailed inline comments, a developer wiki, and sample scenes demonstrate best practices for extending the engine.

---

## Configuration

### Prerequisites

| Tool | Minimum Version | Purpose |
|------|----------------|----------|
| Unity | 2021.3 LTS | Core engine and editor |
| .NET | 6.0 SDK | Build scripts and editor extensions |
| Git | 2.30+ | Source control |
| Python | 3.9+ (optional) | Asset processing scripts |
| Visual Studio / Rider | 2022 | C# development environment |

### Repository Structure

```
CarX-Drift-Racing/
├─ Assets/ # Unity project assets
│ ├─ Scripts/ # C# source files
│ │ ├─ Core/ # Core engine (physics, input)
│ │ ├─ Vehicles/ # Vehicle components and prefabs
│ │ ├─ AI/ # Opponent AI logic
│ │ └─ UI/ # UI Toolkit widgets
│ ├─ Models/ # 3‑D models (FBX, GLTF)
│ ├─ Textures/ # PBR textures
│ └─ Audio/ # SFX and music
├─ ProjectSettings/ # Unity editor settings
├─ Packages/ # Unity Package Manager dependencies
├─ Tests/ # Automated test suite
│ ├─ PlayMode/ # Integration tests
│ └─ EditMode/ # Unit tests
├─ Tools/ # Helper scripts (Python, Bash)
│ └─ asset_processor.py
├─ Docs/ # Markdown documentation
│ ├─ GettingStarted.md
│ └─ Architecture.md
└─ README.md # This file
```

### Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `CARX_ROOT` | Absolute path to the project root (used by CI scripts). | `C:\Dev\CarX-Drift-Racing` |
| `CARX_ENABLE_PROFILING` | Toggle Unity Profiler on startup (`true`/`false`). | `true` |
| `CARX_LOG_LEVEL` | Minimum log severity (`Info`, `Warning`, `Error`). | `Info` |

### Build Settings

1. Open **File → Build Settings** in Unity.
2. Select the target platform (e.g., **PC, Mac & Linux Standalone**).
3. Choose **Development Build** for debugging or **Release** for distribution.
4. Set **Scripting Backend** to **IL2CPP** for maximum performance on consoles.
5. Click **Build** and specify the output directory.

---

## Usage Steps

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/CarX-Drift-Racing.git
cd CarX-Drift-Racing
```

### 2. Open the Project in Unity

- Launch Unity Hub.
- Click **Add** → navigate to the cloned folder and select the `CarX-Drift-Racing` directory.
- Wait for Unity to import assets and resolve packages (first launch may take a few minutes).

### 3. Install Required Packages

The project uses Unity’s Package Manager (UPM). Most dependencies are declared in `manifest.json`, but if any are missing, run:

```bash
unity -projectPath . -executeMethod UnityEditor.PackageManager.Client.Resolve
```

### 4. Configure the Editor

- Open **Edit → Project Settings → Player**.
- Under **Other Settings**, ensure **Active Scripting Backend** matches your target (Mono for quick iteration, IL2CPP for final builds).
- Set **Api Compatibility Level** to **.NET Standard 2.1**.

### 5. Run the Sample Scene

1. In the **Project** window, navigate to `Assets/Scenes/SampleDriftScene.unity`.
2. Double‑click to open it.
3. Press **Play** (or `Ctrl + P`).
4. Use the default controls:
 - **W / Up Arrow** – Accelerate
 - **S / Down Arrow** – Brake / Reverse
 - **A / Left Arrow** – Steer Left
 - **D / Right Arrow** – Steer Right
 - **Space** – Handbrake (initiates drift)

### 6. Customize a Vehicle

- Select a car prefab under `Assets/Prefabs/Vehicles`.
- In the **Inspector**, you will see modular components: **Engine**, **Transmission**, **Suspension**, **TireModel**, **Aerodynamics**.
- Adjust parameters such as `maxTorque`, `gearRatios`, `camberAngle`, or `dragCoefficient`.
- Click **Apply** to save changes to the prefab.

### 7. Create a New Track

1. Open **Window → CarX → Track Builder**.
2. Click **Add Control Point** to define the spline.
3. Drag points in the Scene view to shape the track layout.
4. Assign surface types to each segment (e.g., `Asphalt`, `Wet`).
5. Save the track as a ScriptableObject (`Assets/Tracks/MyCustomTrack.asset`).

### 8. Build the Game

Follow the **Build Settings** instructions above, then distribute the generated executable or package.

---

## Troubleshooting

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| **Scene fails to load, error `NullReferenceException` in `VehicleController`** | Missing component reference (e.g., `Rigidbody` not attached). | Open the affected prefab, ensure a **Rigidbody** component is present and correctly assigned in the script inspector. |
| **Drift feels too “sticky” – cars rarely lose traction** | Tire model parameters are set to unrealistic values (`lateralStiffness` too high). | Reduce `lateralStiffness` in the **TireModel** component or use the provided `DefaultTireProfile` asset. |
| **AI opponents ignore the race line** | AI state machine not initialized due to missing `AIManager` in the scene. | Add the **AIManager** prefab to the scene hierarchy and assign the correct **Waypoint** set. |
| **Editor freezes when opening the Track Builder** | Large number of control points (> 10,000) causing UI overload. | Split the track into multiple segments or reduce the point count. |
| **Build fails with `IL2CPP` error: `cannot find UnityEngine.dll`** | Unity installation corrupted or path not added to system environment. | Re‑install Unity Hub, then reinstall the 2021.3 LTS version. Verify that `Unity.exe` is reachable from the command line. |
| **Audio cuts out after a few minutes of gameplay** | Audio source pool exhausted because `maxSources` is too low. | Increase `maxSources` in **AudioManager** settings or enable **Dynamic Allocation**. |
| **Performance drops on low‑end hardware** | Shadow quality set to **High** and post‑processing stack enabled. | Lower **Shadow Resolution**, disable **Ambient Occlusion**, and set **Render Scale** to 0.75 in the Quality Settings. |
| **Unit tests do not run, showing “Assembly not found”** | Test assemblies not compiled due to missing `Assembly Definition` reference. | Open `Tests/AssemblyDefinitions` and add a reference to the main `CarX.Core` assembly. Re‑run the tests. |
| **Git conflicts when merging `Assets/Models`** | Binary model files cause merge difficulties. | Use Git LFS for large binary assets or coordinate model changes through a dedicated asset branch. |

If you encounter an issue not listed here, please check the **GitHub Issues** page for similar reports or open a new issue with a detailed description, steps to reproduce, and relevant log excerpts.

---
