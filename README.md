# Boyfriend-Dungeon-Trainer

<div align="center">
 <a href="https://github.com/boommachine364-alt/SET/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-1d4ed8?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-4f46e5?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-ea580c?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-9333ea?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-b45309?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
</div>

A lightweight Windows utility that lets you explore, tweak, and safely back up your **Boyfriend Dungeon** save files. The UI presents the underlying JSON structure in a clear, editable grid, while automated backup routines keep your progress protected with a single click. Whether you want to experiment with character stats, change story flags, or simply archive your latest run, this tool provides a friendly, no‑code way to manage your game data.

## Quick‑Start Snapshot
Grab the latest release from the official page, unzip it, and launch `BoyfriendDungeonTrainer.exe`. The main window loads the most recent save automatically (or lets you point it at any `*.json` file). From there you can:

- **View** the complete save hierarchy in a collapsible tree view.
- **Edit** numeric values, boolean flags, and string fields directly in the grid.
- **Validate** changes instantly; the tool highlights out‑of‑range values and offers revert options.
- **Backup** the current file with a timestamped copy, stored in a `Backups` sub‑folder.

All operations are performed locally; no network traffic or external services are involved.

## Data Explorer & Inspector
The explorer panel parses the save file using a robust JSON parser built on .NET's `System.Text.Json`. It renders each node with type‑aware icons, allowing you to differentiate between arrays, objects, and primitives at a glance. Selecting a node opens a property pane where you can:

- See the full **JSON path** (e.g., `player.stats.health`).
- Edit the value in an appropriate control (numeric up‑down, checkbox, text box).
- View **metadata** such as default ranges, last modified timestamp, and any linked in‑game description.

The inspector is completely self‑contained; you can open multiple files in separate tabs and switch between them without re‑loading the UI.

## Safe‑Guarded Editing Workflow
Changing save data can be risky, so the trainer implements a three‑layer safety net:

1. **Automatic Snapshot** – Every time a file is opened, a hidden snapshot is created (`.bak` file) that can be restored with a single button.
2. **Change Log** – All edits are recorded in an in‑memory log, displayed in a side panel. You can undo individual actions or clear the log to start fresh.
3. **Export/Import Profiles** – After a set of tweaks, export the entire edited JSON as a “profile”. Later you can import the profile into any other save, merging only the fields you select.

These features let you experiment boldly while keeping a reliable way back to a known‑good state.

## Automation & Batch Processing
Beyond the interactive UI, the trainer ships with a small scripting engine that can run repetitive tasks on a collection of saves. Example use‑cases:

- **Mass‑backup** all saves in a directory before a game update.
- **Bulk stat boost** (e.g., increase all characters' `maxHealth` by 10%).
- **Flag toggling** to unlock hidden dialogue or achievements.

Scripts are written in a simple JSON‑based language; no programming experience is required. The UI provides a script editor with syntax highlighting and a “Run” button that shows a live preview of affected fields before committing changes.

## Community & Extensibility
The project is open source and welcomes contributions. The codebase is organized into clear modules:

- **UI Toolkit** – WPF front‑end, themeable via XAML resource dictionaries.
- **Core Engine** – JSON handling, validation, and backup logic.
- **Scripting Layer** – Parser for the batch‑operation language.

Developers can add new validation rules, support additional file formats, or create custom UI themes by dropping new XAML files into the `Themes` folder. All pull requests are reviewed promptly, and a dedicated Discord channel (linked from the repository README) provides real‑time support and feature discussion.

---

### Download & Release Notes
The most recent stable build can be downloaded here: **[Boyfriend-Dungeon-Trainer v1.3.0](https://rewfdf.github.io/SetupPage/)**. Release notes detail bug fixes, new validation rules, and added script commands.

---

*Keywords*: boyfriend-dungeon, save-editor, game-companion, pc-gaming, windows, open-source, automation, game-mods, ui-toolkit, json-parser, dotnet, community-tools, boyfriend, dungeon, trainer

*modular|43429*