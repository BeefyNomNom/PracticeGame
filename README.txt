# PracticeGame

A modern, team-ready Roblox project managed with Rojo, Rokit, Wally, and Luau developer tooling.

---

## 🛠️ Toolchain & Stack

This project uses [Rokit](https://github.com/rojo-rbx/rokit) as the toolchain manager to ensure all collaborators run identical tool versions locally:

* [Rojo](https://rojo.space/) (v7.7.0) – Live-syncing code from the local filesystem (VS Code) into Roblox Studio in real time.
* [Wally](https://wally.run/) (v0.3.2) – Luau package manager for managing third-party libraries (e.g., Janitor, Promise, Signal).
* [StyLua](https://github.com/JohnnyMorganz/StyLua) (v2.5.2) – Opinionated, automated code formatter for Luau.
* [Selene](https://github.com/Kampfkarren/selene) (v0.31.0) – Static code analysis linter to catch runtime bugs, typos, and unused variables.

---

## 📁 Repository Structure

```text
PracticeGame/
├── .vscode/               # VS Code workspace settings & linter rules
├── src/                   # Source code synced directly to Roblox Studio
│   ├── client/            # Client-side scripts (StarterPlayerScripts / StarterGui)
│   ├── server/            # Server-side scripts (ServerScriptService)
│   └── shared/            # Shared modules & utilities (ReplicatedStorage)
├── default.project.json   # Rojo project mapping configuration
├── rokit.toml             # Rokit toolchain version definitions
├── wally.toml             # Wally dependency specifications
├── .gitignore             # Excludes generated Roblox binaries (.rbxl/.rbxlx) & cache
└── README.md              # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed on your machine:
1. [Git](https://git-scm.com/)
2. [Rokit](https://github.com/rojo-rbx/rokit)
3. [Roblox Studio](https://create.roblox.com/) with the Rojo Plugin installed

### Local Setup for Collaborators

1. Clone the Repository:
   ```bash
   git clone https://github.com/BeefyNomNom/PracticeGame.git
   cd PracticeGame
   ```

2. Install Locked Toolchain via Rokit:
   ```bash
   rokit install
   ```

3. Install Dependencies via Wally:
   ```bash
   wally install
   ```

4. Start the Rojo Sync Server:
   ```bash
   rojo serve
   ```

5. Connect in Roblox Studio:
   * Open Roblox Studio and navigate to My Games (or Shared with Me if collaborating).
   * Open PracticeGame.
   * Download the Rojo.rbxm here: https://github.com/rojo-rbx/rojo/releases#release-v7.7.0  
   * Put this inside of your Roblox Studio Plugins folder
   * Open the Plugins tab, click the Rojo plugin icon, and press Connect.

---

## 💻 Daily Development Workflow

### Scripting & Code (VS Code)
* Write all code inside the src/ directory in VS Code.
* Saving any file (Ctrl + S) automatically syncs code to Roblox Studio via Rojo.
* Always run git pull before starting work to fetch the latest commits from teammates.
* Commit and push your code updates:
  ```bash
  git add .
  git commit -m "Add feature description"
  git push
  ```

### 3D Assets, UI, & Map Building (Roblox Studio)
* Build models, assemble UI, or alter lighting directly inside Roblox Studio with Team Create enabled.
* Studio automatically syncs 3D/UI changes to the cloud for all active collaborators.
* Script edits received via Rojo sync through Team Create to all connected team members.

---

## 🧰 Useful Commands

| Action | Command |
| :--- | :--- |
| Start Rojo Server | `rojo serve` |
| Install Tool Versions | `rokit install` |
| Install Packages | `wally install` |
| Format Luau Code | `stylua src/` |
| Lint Code for Errors | `selene src/` |
