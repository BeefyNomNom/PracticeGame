# PracticeGame

A Roblox project managed with **Rojo**, **Rokit**, and modern Luau toolchains.

---

## 🛠️ Toolchain & Stack

This repository uses [Rokit](https://github.com/rojo-rbx/rokit) to manage tool versions deterministically:

* **[Rojo](https://rojo.space/)** (`7.7.0`) – Live-syncing code between the filesystem and Roblox Studio.
* **[Wally](https://wally.run/)** (`0.3.2`) – Package manager for Luau dependencies.
* **[StyLua](https://github.com/JohnnyMorganz/StyLua)** (`2.5.2`) – Opinionated Luau code formatter.
* **[Selene](https://github.com/Kampfkarren/selene)** (`0.31.0`) – Static analysis linter for Luau code.

---

## 📁 Repository Structure

```text
PracticeGame/
├── .vscode/               # VS Code configuration
├── src/                   # Source code synced to Roblox Studio
│   ├── client/            # StarterPlayerScripts / Client-side logic
│   ├── server/            # ServerScriptService / Server-side logic
│   └── shared/            # ReplicatedStorage / Shared modules
├── default.project.json   # Rojo project mapping
├── rokit.toml             # Rokit toolchain definitions
├── .gitignore             # Ignored Roblox place/model binaries
└── PracticeGame.rbxlx     # Local development place file

🚀 **Getting Started**
Prerequisites

Ensure you have Rokit installed on your system. Rokit will automatically install the correct versions of Rojo, Wally, StyLua, and Selene defined in rokit.toml.
Local Setup

    Clone the repository:
    Bash
    git clone [https://github.com/BeefyNomNom/PracticeGame.git](https://github.com/BeefyNomNom/PracticeGame.git)
    cd PracticeGame
    
    Install tools via Rokit:
    Bash
    rokit install
  
    Start the Rojo sync server:
    Bash
    rojo serve

    Connect in Roblox Studio:
        Open PracticeGame.rbxlx in Roblox Studio.
        Open the Rojo Plugin tab and click Connect.

🔄 Workflow & Version Control
    Scripts (src/): Written in VS Code, saved locally, and automatically tracked by Git.
    3D Assets & UI: Created/edited directly in Roblox Studio and saved to PracticeGame.rbxlx.
    Ignored Binaries: Place files (.rbxl/.rbxlx) and sourcemaps are kept out of Git via .gitignore to keep commits clean.
