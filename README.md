# DarkSouls‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0369a1?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-ea580c?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-dc2626?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-d97706?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

**Repository Overview**
Welcome to **DarkSouls‑Cheats**, a community‑driven collection of utilities, scripts, and configuration files that enhance the gameplay experience of *Dark Souls* (including the original, *Dark Souls II*, *Dark Souls III* and *Sekiro*). The project is built around the principle of providing players with flexible, transparent tools that can be used to experiment with game mechanics, improve accessibility, or simply have a little extra fun while respecting the spirit of the original titles.

> **Note:** All code in this repository is intended for **single‑player** use only. It is not designed to affect online play or to provide any advantage in competitive environments.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started – Installation Guide](#getting-started---installation-guide)
3. [How to Use – Practical Examples](#how-to-use---practical-examples)
4. [Configuration Options – Full Reference Table](#configuration-options---full-reference-table)
5. [Supported Platforms & Compatibility Matrix](#supported-platforms--compatibility-matrix)
6. [Contributing – How You Can Help](#contributing---how-you-can-help)
7. [License – Legal Information](#license---legal-information)
8. [Acknowledgements & Community Resources](#acknowledgements--community-resources)

---

## Introduction

*Dark Souls* is celebrated for its demanding combat, deep lore, and intricate world design. Yet, the very elements that make the series memorable can also present barriers for newcomers or players with specific accessibility needs. **DarkSouls‑Cheats** supplies a curated set of scripts written in Python, PowerShell, and native DLL patches that let you:

* Adjust player health, stamina, or equip load on the fly.
* Toggle enemy aggression or respawn rates.
* Modify environmental variables such as lighting, fog density, or camera distance.
* Enable “god‑mode”‑style invulnerability for testing or learning purposes.
* Automate repetitive tasks (e.g., farming a specific item) through safe, repeatable macros.

All tools are **open‑source**, well‑documented, and designed to be reversible. The repository follows a modular architecture: each game version has its own sub‑directory, and each feature lives in an isolated module that can be imported or executed independently.

---

## Getting Started – Installation Guide

Below is a step‑by‑step guide that walks you through preparing your environment, obtaining the necessary dependencies, and deploying the scripts for your chosen title.

### 1. Prerequisite Check

| Requirement | Minimum Version | Why It Matters |
|-------------|----------------|----------------|
| **Operating System** | Windows 10 (64‑bit) or later | The primary binaries target the DirectX‑based Windows builds of the games. |
| **Python** | 3.10 or newer (recommended 3.11) | Core scripts use type‑hinted Python and rely on modern standard‑library features. |
| **Visual C++ Redistributable** | 2015‑2022 | Required for compiled DLLs that hook into the game process. |
| **Steam / GOG / Epic Launcher** | Latest client | The installer expects the game to be launched through a standard launcher. |

### 2. Clone the Repository

Open a terminal (PowerShell or CMD) and run:

```bash
git clone https://github.com/yourusername/DarkSouls-Cheats.git
cd DarkSouls-Cheats
```

If you prefer a shallow clone to reduce download size:

```bash
git clone --depth 1 https://github.com/yourusername/DarkSouls-Cheats.git
```

### 3. Create a Virtual Environment

Isolating the Python dependencies prevents conflicts with other projects.

```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1 # PowerShell
# or
.\.venv\Scripts\activate.bat # CMD
```

### 4. Install Python Packages

All required libraries are listed in `requirements.txt`. Install them with pip:

```bash
pip install -r requirements.txt
```

Key packages include:

* **psutil** – process enumeration and safe termination.
* **pywin32** – Windows API bindings for memory manipulation.
* **pymem** – high‑level wrapper for reading/writing process memory.
* **rich** – colourful console output for better readability.

### 5. Build Native Components (Optional)

Some utilities ship pre‑compiled for convenience, but you can rebuild them for your specific hardware:

```bash
cd src/native
cmake -S . -B build -A x64
cmake --build build --config Release
```

The resulting `.dll` files will be placed in `build/Release`.

### 6. Verify Installation

Run the health‑check script to confirm everything is ready:

```bash
python tools/health_check.py
```

You should see a green “All systems operational” message. If any warnings appear, consult the troubleshooting section in the documentation (`docs/troubleshooting.md`).

---

## How to Use – Practical Examples

The following examples illustrate common workflows. Each command can be executed from the repository root after activating the virtual environment.

### Example 1 – Boost Player Health

```bash
python scripts/modify_stats.py --game ds1 --stat health --value 9999
```

*What happens?*
The script attaches to the running `DarkSouls.exe` process, locates the memory address that stores the player’s current health, and writes the value `9999`. The change is reflected instantly in‑game.

### Example 2 – Toggle Enemy Aggression

```bash
python scripts/toggle_ai.py --game ds2 --mode passive
```

*Result:*
All standard enemies become non‑hostile, allowing you to explore the world without combat interruptions. Switch back to `--mode normal` to restore default behavior.

### Example 3 – Adjust Camera Distance

```bash
python scripts/camera_control.py --distance 12.5
```

*Explanation:*
The camera is moved further back, providing a broader view of the battlefield. This is particularly helpful for players who use external monitors or prefer a cinematic perspective.

### Example 4 – Automated Item Farming

```bash
python scripts/farm_loop.py --item "Soul of a Proud Knight" --count 50 --delay 2
```

*How it works:*
The script repeatedly kills the target enemy, collects the specified item, and waits `2` seconds between each iteration. All actions are logged to `logs/farm.log`.

### Example 5 – Enable Debug Overlay

```bash
python scripts/debug_overlay.py --enable
```

*Outcome:*
A semi‑transparent HUD appears, showing real‑time statistics such as frame time, memory usage, and current player coordinates. Useful for speed‑runners and modders alike.

> **Tip:** All scripts support a `--help` flag that prints a comprehensive list of arguments and usage notes.

---

## Configuration Options – Full Reference Table

Below is a consolidated table of the most frequently used command‑line options across the project. Each entry includes a short description, accepted values, and default behavior.

| Option | Accepted Values | Default | Description |
|--------|----------------|---------|-------------|
| `--game` | `ds1`, `ds2`, `ds3`, `sekiro` | *required* | Selects which title the script should target. |
| `--stat` | `health`, `stamina`, `equip_load`, `poise` | *required for modify_stats* | The player attribute to modify. |
| `--value` | Integer (0‑99999) | N/A | New numeric value for the chosen stat. |
| `--mode` | `normal`, `passive`, `aggressive` | `normal` | Determines AI behavior for enemy toggling. |
| `--distance` | Float (0.0‑20.0) | `5.0` | Camera distance multiplier. |
| `--item` | String (exact in‑game name) | N/A | Name of the item to farm or manipulate. |
| `--count` | Integer (1‑9999) | `1` | Number of repetitions for loops or farms. |
| `--delay` | Float (seconds) | `1.0` | Pause between automated actions. |
| `--enable` / `--disable` | Flag | N/A | Turns a boolean feature on or off. |
| `--log` | Path to file | `logs/<script>.log` | Destination for detailed logs. |
| `--quiet` | Flag | Off | Suppresses console output, only writes to log. |
| `--profile` | `default`, `performance`, `compatibility` | `default` | Chooses a preset configuration profile. |
| `--dry-run` | Flag | Off | Simulates actions without writing to memory. |
| `--output-format` | `json`, `yaml`, `txt` | `txt` | Determines format of generated reports. |

For a complete list of options specific to each script, refer to the individual `README.md` files located inside each sub‑directory (`/scripts/`, `/tools/`).

---
