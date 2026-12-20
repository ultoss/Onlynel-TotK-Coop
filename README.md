# Onlynel Co-op — Local Split-Screen Multiplayer & Custom Launcher

**Onlynel** is a local split-screen co-op modification, custom Zonai-styled launcher, and session overlay for the PC static recompilation project (game version **1.4.3**).

> **Status:** Public Beta (`v1.0.0-beta`)

---

## ✨ Key Features

* **Real-Time Shared World:** Two players explore together on a single PC with full character model, skeleton (127/127 bones), animation, and equipment synchronization (`coop_client.dll`).
* **Custom Zonai-Themed Launcher:** Sleek dark-emerald & gold UI with horizontal/vertical split-screen presets, live controller assignment (P1 / P2), and session management.
* **Automated `CoopPeer` Generation:** The installer automatically generates `mods\CoopPeer` and 1.4.3 equipment tables locally from your existing installation's RomFS.
* **Optional Linkle Skin Support:** Easily assign the public Linkle mod to Player 2 directly inside the installer wizard.
* **Safe Installation & Rollback:** Automatically backs up modified files to `_backup_vanilla` before installation.

---

## 📋 Requirements

* **OS:** Windows 10 / 11 (x64)
* **Base Game:** A legally dumped and compiled PC build (**v1.4.3**, built via `Setup-0.5.3`) with a compatible **Onlynel HostV1** runtime (source extension included in the release).
* **Controllers:** Two separate input devices (e.g., DualSense + Switch Pro / Xbox controller, or Controller + Keyboard).
  * *Known Beta Limitation:* Two identical controllers sharing the exact same `VID/PID` are not yet distinguished in `beta 1.0.0`.

---

## 🚀 Installation Guide

1. **Prepare the Base Build:** Install/compile your clean PC build (v1.4.3) into a dedicated folder (e.g., `D:\Games\zelda-coop`). Ensure `romfs\romfs.bin`, `exefs\`, and `build-kit\` are present.
2. **Download the Release:** Grab **`Onlynel_beta_1.0.0.zip`** from the [Releases](../../releases) page and extract it to a separate folder.
3. **Run the Installer:** Launch `Onlynel_Setup_beta_1.0.0\Onlynel Setup.exe`.
4. **Configure Paths:**
   * Select your installed game directory.
   * *(Optional)* Select your unpacked **Linkle** mod folder if you want Player 2 to use the Linkle model.
5. **Install:** Click **«Установить Onlynel» (Install Onlynel)**. The wizard will automatically generate `mods\CoopPeer` from your local RomFS, install the local server, launcher, overlay, and register `coop_client.dll`.
6. **Play:** Launch **Onlynel** from your Desktop shortcut (`OnlynelLauncher\Onlynel.exe`), assign controllers for P1 and P2, and click **PLAY CO-OP**.

---

## ⚖️ Legal Disclaimer & Licenses

* **No Game Assets Included:** This repository and its release archives contain **zero** copyrighted game files, RomFS data, dumps, encryption keys, or pre-compiled game executables. Users must supply their own legally obtained copy.
* **Open-Source Licenses:** Third-party components and host interface headers are distributed under the **MIT License** (see the `licenses/` directory inside the release archive).

