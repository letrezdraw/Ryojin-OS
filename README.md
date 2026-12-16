<div align="center">

# 龍神 Ryojin OS

**Bare-Metal-Feel, Enthusiast-Grade Linux Gaming Distribution**

[![Arch Linux](https://img.shields.io/badge/Base-CachyOS%20%2F%20Arch%20Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)](https://cachyos.org/) [![Hyprland](https://img.shields.io/badge/Compositor-Hyprland%20%2B%20Gamescope-00D8FF?style=for-the-badge&logo=wayland&logoColor=black)](https://hyprland.org/) [![Architecture](https://img.shields.io/badge/Arch-x86__64--v3%20%2F%20v4-FF6B00?style=for-the-badge)](#) [![License](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-blueviolet?style=for-the-badge)](https://polyformproject.org/licenses/noncommercial/1.0.0/) [![Status](https://img.shields.io/badge/Status-v1.0%20In%20Development-success?style=for-the-badge)](#roadmap)

*Deterministic frame pacing. Zero-overhead modularity. Frictionless Windows dual-boot.*

[Architecture Blueprint](./custom_gaming_os_blueprint.md) • [Features](#-key-features) • [Build from Source](#-building-the-iso) • [Roadmap](#-roadmap)

</div>

---

## 🎯 Overview

**Ryojin OS** is a high-performance Linux gaming distribution engineered for competitive esports players, high-refresh-rate desktop gamers, and power users.

Built on top of **CachyOS (`x86_64-v3`/`v4`)**, **Hyprland**, and **Gamescope**, Ryojin OS combines rolling-release graphics velocity with **BTRFS + Limine** atomic snapshot recovery, an opt-in **Jarvis AI** system daemon with zero background overhead when disabled, and one-click **UEFI Windows dual-booting** for kernel-level anti-cheat titles.

---

## ⚡ Key Features

* **🚀 Ultra-Low-Latency Kernel & Scheduling:** Powered by `linux-cachyos` (Clang ThinLTO, `1000Hz`, `PREEMPT`, native `/dev/ntsync`) and `sched_ext` (`scx_lavd`) to prioritize frame pacing and 1%/0.1% lows.
* **🖥️ Competitive Display Pipeline:** Pre-configured **Hyprland** (`allow_tearing`, fullscreen VRR, zero-bloat window rules) paired with `ryojin-scope` (Gamescope wrapper) for clean HDR10 and multi-monitor cursor confinement.
* **🛡️ Atomic Rollbacks Without Immutability Friction:** Automated **BTRFS + Snapper** pre/post-update snapshots exposed directly in the **Limine UEFI** bootloader—recover from a broken GPU driver in under 30 seconds while keeping full `pacman` flexibility.
* **🤖 Opt-In "Jarvis" AI Subsystem:** Modular `systemd` target (`jarvis.target`) selected during first-boot OOBE.
  * **Pure Gaming Mode:** `0 MB` RAM, `0 MB` VRAM, `0` background processes.
  * **Tactical Mode:** Local (`llama.cpp`) or Hybrid Cloud inference with voice control (`faster-whisper` + `piper-tts`), strict Polkit/D-Bus security, and automatic `< 250ms` VRAM eviction when a fullscreen game launches.
* **🔄 Seamless Windows Dual-Boot:** One-click and voice-activated `reboot-to-windows` via `efibootmgr --bootnext`, plus automated `ntfs3` + Proton `compatdata` symlink management so you never have to download games twice.

---

## 📂 Repository Structure

```text
Ryojin/
├── archiso/                   # Custom archiso profile & Calamares installer configs
├── packages/                  # PKGBUILDs for ryojin-core-repo
│   ├── ryojin-hyprland-config/
│   ├── ryojin-gaming-env/
│   ├── ryojin-dualboot-utils/
│   └── ryojin-jarvis-suite/
├── scripts/                   # Build, repo-add, and QEMU/KVM testing scripts
├── docs/                      # Architecture specs & benchmark reports
│   └── custom_gaming_os_blueprint.md
└── README.md
```

---

## 🛠️ Building the ISO

### Prerequisites

* An Arch Linux or CachyOS host system
* `archiso`, `base-devel`, and `git` installed

### Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/Ryojin.git
cd Ryojin

# 2. Build custom packages into the local ryojin-core-repo
./scripts/build-packages.sh

# 3. Compile the Ryojin OS ISO
sudo mkarchiso -v -w /tmp/ryojin-work -o ./out ./archiso
```

> **Note:** To test the generated ISO locally with UEFI support, boot `./out/ryojin-*.iso` in QEMU/KVM with OVMF enabled.

---

## 🗺️ Roadmap

* \[x\] **Architecture & Engineering Specification (`v1.0`)**
* \[ \] **Phase 1:** Core CachyOS + Hyprland dotfiles, `sysctl` tuning, and `ryojin-scope` wrapper
* \[ \] **Phase 2:** `reboot-to-windows`, Polkit rules, and `ryojin-ntfs-compat.service`
* \[ \] **Phase 3:** First-boot OOBE wizard, Jarvis D-Bus broker, and Hyprland VRAM watchdog
* \[ \] **Phase 4:** Automated `mkarchiso` CI pipeline and SteamOS 3 / Bazzite benchmark suite

---

## 🤝 Contributing

Contributions, bug reports, and performance benchmarks are welcome! Please read the [Architecture & Engineering Specification](./custom_gaming_os_blueprint.md) before opening a Pull Request to ensure alignment with Ryojin OS's zero-overhead and security tenets.

---

## 📄 License

Distributed under the **[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/)**. See [`LICENSE`](./LICENSE) for more information.
