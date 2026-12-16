# Ryojin OS: Master Architecture & Engineering Specification

**Version:** 3.0 (Final Production Blueprint)\
**Target Microarchitecture:** `x86_64-v3` / `x86_64-v4` (AVX2 / AVX-512)\
**Core Stack:** CachyOS (Arch Linux) + Hyprland + Gamescope + Proton/UMU + Modular "Jarvis" AI + Seamless UEFI Dual-Boot

---

## Table of Contents

 1. [Executive Summary & Core Tenets](#1-executive-summary--core-tenets)
 2. [Competitive Positioning (vs. SteamOS, Bazzite, Nobara)](#2-competitive-positioning)
 3. [High-Level System Architecture](#3-high-level-system-architecture)
 4. [Low-Level OS, Kernel & Graphics Pipeline](#4-low-level-os-kernel--graphics-pipeline)
 5. [Storage Topology & Atomic Recovery (BTRFS + Limine)](#5-storage-topology--atomic-recovery)
 6. [Modular "Jarvis" AI Subsystem (Zero-Overhead & Hardened)](#6-modular-jarvis-ai-subsystem)
 7. [Seamless Windows Dual-Boot & Shared Game Storage](#7-seamless-windows-dual-boot--shared-game-storage)
 8. [Reproducible ISO & CI/CD Packaging (`archiso` + Calamares)](#8-reproducible-iso--cicd-packaging)
 9. [Quality Assurance, Telemetry & Release Gating](#9-quality-assurance-telemetry--release-gating)
10. [Phased Engineering Roadmap](#10-phased-engineering-roadmap)

---

## 1. Executive Summary & Core Tenets

**Ryojin OS** is an industry-grade, bare-metal-feel Linux gaming distribution engineered for competitive esports players, hardware enthusiasts, and power users. While console-first distributions lock down the root filesystem or prioritize controller-only interfaces, Ryojin OS merges the raw scheduling throughput of **CachyOS**, the deterministic low-latency frame pacing of **Hyprland + Gamescope**, a strictly opt-in **AI system daemon ("Jarvis")**, and frictionless **UEFI Windows interoperability** for kernel-level anti-cheat titles.

### Core Engineering Tenets

1. **Deterministic Frame Pacing Over Peak FPS:** Eliminate micro-stutter and input lag via `sched_ext` (`scx_lavd`), native `ntsync`, expanded shader caches, and direct scanout tearing.
2. **Verifiable Zero-Overhead Modularity:** When disabled, the Jarvis AI stack is masked at the `systemd` level—guaranteeing **$0.0\%$ CPU, $0\text{ MB}$ RAM, and $0\text{ MB}$ VRAM** footprint.
3. **Atomic Recoverability Without Immutability Friction:** Pair rolling-release graphics stacks (Mesa/NVIDIA) with automated **BTRFS + Snapper + Limine** bootable snapshots.
4. **First-Class Hybrid Computing:** Treat Windows 11 dual-booting (for Vanguard, Ricochet, and kernel-level EAC) as a single-click or voice-triggered UEFI state transition with shared game storage.

---

## 2. Competitive Positioning

| Feature / Metric | **SteamOS 3 (Holo)** | **Bazzite (Universal Blue)** | **Nobara Linux** | **Ryojin OS (v3.0)** |
| :--- | :--- | :--- | :--- | :--- |
| **Base & Update Model** | Arch (Immutable A/B) | Fedora Atomic (`rpm-ostree`) | Fedora (DNF) | **Arch / CachyOS (Rolling + BTRFS Snapshots)** |
| **CPU Optimization** | Generic `x86-64` | Generic `x86-64` | Generic `x86-64` | **Native `x86-64-v3` / `v4` + LTO/PGO** |
| **CPU Scheduler** | Standard EEVDF | Standard EEVDF | Patched EEVDF | **`sched_ext` (`scx_lavd` Latency-Aware)** |
| **Display Compositor** | Gamescope + KDE | Gamescope + KDE/GNOME | KDE / GNOME | **Hyprland (Tearing/VRR) + Nested Gamescope** |
| **Package Velocity** | Slow (Valve QA gated) | Fast (Image-based) | Fast (Maintainer) | **Immediate (Upstream + CachyOS Repo)** |
| **Windows Dual-Boot** | Unsupported / Fragile | Manual Setup | Manual Setup | **Native 1-Click `efibootmgr` + Shared Storage** |
| **OS-Level AI Control** | None | None | None | **Opt-In Modular `systemd` Daemon (Jarvis)** |
| **Target Audience** | Handheld / Living Room | Console-PC / Appliance | Desktop / Streamer | **Enthusiast, Competitive & Power Gamer** |

---

## 3. High-Level System Architecture

```text
+-----------------------------------------------------------------------------------+
|                              USER SPACE & LAUNCHERS                               |
|  [Steam / Proton-CachyOS]  [Heroic / Lutris / UMU]  [Jarvis AI (Opt-In Masked)]   |
+-----------------------------------------------------------------------------------+
|                            COMPOSITOR & IPC LAYER                                 |
|   [Hyprland (Wayland, VRR, Tearing)] <---> [Gamescope Micro-Compositor (HDR)]     |
|          | (socket2.sock IPC)                                                     |
|          +--> [VRAM Eviction Watchdog] (Auto-unloads local LLM on fullscreen)     |
+-----------------------------------------------------------------------------------+
|                        SYSTEM DAEMONS & SECURITY LAYER                            |
|   [ananicy-cpp]   [scx_loader (scx_lavd)]   [Polkit + D-Bus Broker (org.ryojin)]  |
+-----------------------------------------------------------------------------------+
|                           KERNEL & STORAGE SUBSYSTEM                              |
|   [linux-cachyos (1000Hz, PREEMPT, ntsync, BBR)]  |  [BTRFS (@, @home, @games)]   |
|   [ZRAM (lz4/zstd)]                               |  [NTFS3 Shared Game Library]  |
+-----------------------------------------------------------------------------------+
|                             FIRMWARE & BOOTLOADER                                 |
|    [Limine UEFI Bootloader] <---> [BTRFS Snapshots]  |  [Windows Boot Manager]    |
+-----------------------------------------------------------------------------------+
```

---

## 4. Low-Level OS, Kernel & Graphics Pipeline

### 4.1 Kernel, Scheduler & Memory Tuning

* **Kernel:** `linux-cachyos` (Clang/LLVM ThinLTO, $1000\text{ Hz}$ tick rate, `PREEMPT`, native `/dev/ntsync`).
* **Scheduler:** `scx_lavd` (Latency-Criticality Aware Virtual Deadline) via `scx_loader` to isolate game render threads and PipeWire audio from background OS jitter.
* **Memory:** ZRAM sized at $50\%\text{–}100\%$ of physical RAM (`lz4`/`zstd`), Transparent Huge Pages (`madvise`), and `ananicy-cpp` with gaming priority rules.

#### Network & VM Latency Tuning (`/etc/sysctl.d/99-ryojin-gaming.conf`)

```ini
# Memory & Swap Tuning for ZRAM + Large Asset Streaming
vm.swappiness = 150
vm.page-cluster = 0
vm.max_map_count = 2147483642
vm.vfs_cache_pressure = 50

# Low-Latency Network Stack (Competitive Multiplayer)
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_fastopen = 3
```

### 4.2 Hyprland & Gamescope Display Pipeline

Hyprland is configured for direct scanout, variable refresh rate (VRR), and immediate page-flips (`wp_tearing_control_v1`) during fullscreen gameplay.

#### `/etc/skel/.config/hypr/conf.d/gaming.conf`

```ini
general {
    allow_tearing = true
}

misc {
    vrr = 2                    # VRR active only in fullscreen
    no_direct_scanout = false  # Bypass compositor for fullscreen frames
}

# Disable visual overhead & enable immediate tearing for games
windowrulev2 = immediate, class:^(steam_app_.*|gamescope)$
windowrulev2 = noblur, fullscreen:1
windowrulev2 = noshadow, fullscreen:1
windowrulev2 = noanim, fullscreen:1
```

### 4.3 Global Gaming & Shader Cache Environment

#### `/etc/environment.d/99-ryojin-gaming.conf`

```ini
# Expanded Shader Caches (Eliminates DX12/Vulkan eviction stutter)
__GL_SHADER_DISK_CACHE=1
__GL_SHADER_DISK_CACHE_SIZE=17179869184
__GL_SHADER_DISK_CACHE_SKIP_CLEANUP=1
MESA_SHADER_CACHE_MAX_SIZE=16G

# Proton / Wine Optimizations
PROTON_USE_NTSYNC=1
PROTON_ENABLE_NVAPI=1
DXVK_STATE_CACHE=1
```

---

## 5. Storage Topology & Atomic Recovery

Ryojin OS uses a strict **BTRFS subvolume layout** paired with **Limine** and `limine-snapper-sync` so broken updates can be rolled back directly from the UEFI boot menu in under $30\text{s}$ without affecting user saves or game libraries.

| Subvolume | Mount Point | Mount Options | Snapper Policy |
| :--- | :--- | :--- | :--- |
| `@` | `/` | `noatime,compress=zstd:1,space_cache=v2` | Pre/Post `pacman` + Daily |
| `@home` | `/home` | `noatime,compress=zstd:1,space_cache=v2` | Optional / User-managed |
| `@games` | `/var/lib/games` | `noatime,nodatacow` | **Excluded** (Zero CoW bloat) |
| `@cache` | `/var/cache` | `noatime,nodatacow` | **Excluded** |
| `@log` | `/var/log` | `noatime,compress=zstd:1` | **Excluded** |

---

## 6. Modular "Jarvis" AI Subsystem

### 6.1 First-Boot OOBE & Zero-Overhead Masking

A lightweight **GTK4/Libadwaita** or **Quickshell** Out-Of-Box Experience (OOBE) wizard runs once on initial login:

* **Pure Gaming Mode (Default):** Runs `systemctl mask jarvis.target jarvis-inference.service jarvis-voice.service`. Guarantees $0\text{ MB}$ RAM/VRAM overhead.
* **Jarvis Tactical Mode:** Enables `jarvis.target`. Supports **Hybrid Cloud API** (100% local VRAM reserved for games) or **Local Quantized Inference** (`llama.cpp` running Qwen 2.5/3 7B `Q4_K_M`) + `faster-whisper` (STT) + `piper-tts` (TTS).

### 6.2 Capability-Based Security (No Raw Shell Access)

To prevent prompt-injection exploits, `jarvisd` runs as an unprivileged user (`User=jarvis`) and communicates **only** through a schema-validated D-Bus/MCP broker.

#### `/etc/polkit-1/rules.d/50-ryojin-jarvis.rules`

```javascript
polkit.addRule(function(action, subject) {
    if ((action.id == "org.ryojin.power.reboot-to-windows" ||
         action.id == "org.ryojin.gaming.set-profile") &&
        (subject.isInGroup("wheel") || subject.user == "jarvis")) {
        return polkit.Result.YES;
    }
});
```

### 6.3 Automatic VRAM Eviction Watchdog

A lightweight Python/Rust daemon listens to Hyprland's IPC socket (`$XDG_RUNTIME_DIR/hypr/$HYPRLAND_INSTANCE_SIGNATURE/.socket2.sock`):

* **On `fullscreen>>1`:** Sends an immediate HTTP `/unload` or `SIGUSR1` to `llama.cpp`, freeing $4\text{–}8\text{ GB}$ of VRAM in $< 250\text{ms}$ and pausing the wake-word listener so in-game voice comms never trigger false positives.
* **On `fullscreen>>0`:** Reloads weights lazily on the next `SUPER + Space` hotkey press.

---

## 7. Seamless Windows Dual-Boot & Shared Game Storage

### 7.1 Physical Isolation & Bootloader

* **Bootloader:** **Limine (UEFI)** for $< 1\text{s}$ boot overhead, native BTRFS snapshot menus, and automatic detection of Windows Boot Manager (`\EFI\Microsoft\Boot\bootmgfw.efi`).
* **Recommended Topology:** Windows 11 on NVMe 0 (with its own 512MB ESP for TPM 2.0 / Secure Boot anti-cheat compliance) and Ryojin OS on NVMe 1 (with a dedicated 2GB FAT32 ESP).

### 7.2 Hardened One-Shot Windows Reboot (`/usr/local/bin/reboot-to-windows`)

```bash
#!/usr/bin/env bash
set -euo pipefail

# Locate exact UEFI BootXXXX entry pointing to Windows Boot Manager
WIN_BOOT_ID=$(efibootmgr -v | awk '/Windows Boot Manager/ && /bootmgfw\.efi/ {match($1, /Boot([0-9A-Fa-f]{4})/, m); print m[1]; exit}')

if [[ -z "${WIN_BOOT_ID}" ]]; then
    if command -v notify-send &>/dev/null; then
        notify-send -u critical "Ryojin Dual-Boot" "Windows Boot Manager (bootmgfw.efi) not found in UEFI NVRAM."
    fi
    exit 1
fi

# Set one-time NextBoot flag (automatically reverts to Ryojin OS on next reboot)
efibootmgr --bootnext "${WIN_BOOT_ID}" >/dev/null
systemctl reboot
```

### 7.3 Shared NTFS Game Library & Proton `compatdata` Fix

NTFS does not support Linux colons (`:`) in filenames, which corrupts Wine/Proton prefixes if stored directly on NTFS.

* **Mount Shared Drive (`/etc/fstab`):**

  ```text
  UUID=<NTFS-UUID> /mnt/SharedGames ntfs3 uid=1000,gid=1000,rw,user,exec,nofail,x-gvfs-show 0 0
  ```
* **Automated Symlink Service (`ryojin-ntfs-compat.service`):** Automatically symlinks `/mnt/SharedGames/SteamLibrary/steamapps/compatdata` to `~/.local/share/Steam/steamapps/compatdata_shared` on the native BTRFS drive. Game assets stream from the shared NTFS partition while Wine prefixes run natively on BTRFS.

---

## 8. Reproducible ISO & CI/CD Packaging

All custom configurations are packaged as `.pkg.tar.zst` artifacts inside `ryojin-core-repo` rather than hardcoded into `airootfs`.

### Core Custom Packages (`ryojin-core-repo`)

1. `ryojin-hyprland-config` — Hyprland, Waybar, Rofi, and Ryojin theme assets.
2. `ryojin-gaming-env` — `sysctl`, `environment.d`, `udev` controller rules, and `ryojin-scope` wrapper.
3. `ryojin-dualboot-utils` — `reboot-to-windows`, Polkit rules, and `ryojin-ntfs-compat.service`.
4. `ryojin-jarvis-suite` — `jarvis.target`, unprivileged `jarvisd`, VRAM watchdog, and OOBE wizard.

### `archiso` Profile Structure

```text
ryojin-iso/
├── profiledef.sh              # ISO metadata, permissions, squashfs (zstd)
├── pacman.conf                # CachyOS v3/v4 repos + ryojin-core-repo
├── packages.x86_64            # linux-cachyos, hyprland, gamescope, calamares, ryojin-*
├── efiboot/                   # Limine live UEFI boot config
└── airootfs/
    └── etc/calamares/         # Pre-configured BTRFS + Limine + Dual-Boot installer modules
```

**Build Command:**

```bash
sudo mkarchiso -v -w /tmp/ryojin-work -o ./out ./ryojin-iso
```

---

## 9. Quality Assurance, Telemetry & Release Gating

Every `v1.0+` release candidate must pass the following automated and bare-metal gates before publication:

1. **Virtualized CI Gate (QEMU/KVM + OVMF UEFI):**
   * Unattended Calamares installation with BTRFS subvolumes and Limine bootloader succeeds with zero errors.
   * Pure Gaming Mode (`jarvis.target` masked) shows $< 1\text{ MB}$ RSS delta compared to a clean CachyOS + Hyprland baseline.
2. **Performance & Frame-Pacing Gate (`MangoHud` + `PresentMon`):**
   * **1% Low** and **0.1% Low FPS** across Vulkan native, DX12 (`VKD3D-Proton`), and DX11 (`DXVK`) benchmarks must match or exceed SteamOS 3 and stay within $\le 3\%$ of Windows 11.
   * **VRAM Eviction Latency:** Local LLM weights must release VRAM in $< 250\text{ms}$ upon fullscreen game launch.
3. **Disaster Recovery Gate:**
   * Simulate a broken NVIDIA/Mesa upgrade, reboot into the previous BTRFS snapshot via Limine, and verify full desktop + game launch restoration in $< 30\text{s}$.

---

## 10. Phased Engineering Roadmap

* **Phase 1 — Core Foundation (Weeks 1–2):** Deploy CachyOS + Hyprland + Limine on bare metal; validate `scx_lavd`, `99-ryojin-gaming.conf`, and `ryojin-scope`.
* **Phase 2 — Dual-Boot & Storage (Week 3):** Finalize `reboot-to-windows`, Polkit policies, and `ryojin-ntfs-compat.service`.
* **Phase 3 — Jarvis AI & OOBE (Weeks 4–6):** Implement the GTK4/Quickshell OOBE wizard, capability-scoped D-Bus/MCP broker, and Hyprland VRAM watchdog.
* **Phase 4 — Packaging & ISO Release (Weeks 7–8):** Publish `ryojin-core-repo`, build the reproducible ISO via `mkarchiso`, and execute the full QA benchmark suite.