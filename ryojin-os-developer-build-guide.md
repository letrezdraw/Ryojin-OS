# 🐉 Ryojin OS: Step-by-Step Developer & Build Guide

This guide walks you through building **Ryojin OS** from scratch—starting from a clean host PC, setting up a CachyOS build VM, connecting **Cursor** for AI-assisted development, compiling custom Arch packages, and generating a bootable `.iso` for both VMs and bare-metal hardware.

---

## Step 0: Prerequisites & Downloads (Host PC)

Install the following tools on your main PC before starting:

| Software | Purpose | Download |
| :--- | :--- | :--- |
| **VMware Workstation Pro** | Runs your CachyOS build VM with 3D acceleration and UEFI support. | Broadcom / VMware official site |
| **CachyOS Desktop ISO** | Base Linux OS installed inside the VM to act as your build factory. | `cachyos.org/download/` |
| **Cursor** | AI code editor connected to the VM via SSH to write configs, PKGBUILDs, and Flame AI. | `cursor.com` |
| **Ventoy** *(for bare-metal)* | Flashes your finished Ryojin `.iso` onto a USB drive without reformatting on every rebuild. | `ventoy.net` |

---

## Phase 1: Set Up the CachyOS Build VM (Your Build Factory)

Build inside a VM first so you can take snapshots and recover from mistakes in seconds without risking your main OS.

### 1. Create the Virtual Machine in VMware

1. Click **Create a New Virtual Machine** → **Custom (advanced)**.
2. Select **Installer disc image file (iso)** and choose your downloaded `cachyos-desktop-linux-*.iso`.
3. Set Guest OS to **Linux** → **Other Linux 6.x kernel 64-bit**.
4. Allocate at least:
   * **CPU:** 4+ cores
   * **RAM:** 8 GB minimum (12–16 GB recommended)
   * **Disk:** 60 GB+ virtual disk (ISO compilation requires \~30 GB of temporary space)
5. Click **Customize Hardware** → **Display** → check **Accelerate 3D graphics**.
6. After creating the VM, go to **VM Settings → Options → Advanced** and set Firmware type to **UEFI**.

### 2. Install CachyOS Inside the VM

1. Boot the VM and click **Launch Installer** → **Online Installation**.
2. **Bootloader:** Select **Limine**.
3. **Partitions:** Select **Erase disk** with **BTRFS**.
4. **Desktop Environment:** Select **Hyprland** (or **KDE Plasma** if Hyprland flickers in VMware—you can still build Ryojin's Hyprland packages from KDE).
5. Complete installation, reboot, and log in.
6. *Verify:* Open a terminal and run `uname -r` — confirm the kernel name includes `cachyos`.

### 3. Enable SSH for Cursor Remote Access

Inside the CachyOS VM terminal, run:

```bash
sudo pacman -Syu --needed openssh
sudo systemctl enable --now sshd
ip -4 addr show
```

Note the IP address listed under `ens33` or `eth0` (e.g., `192.168.x.x`).

* *Verify:* Run `systemctl is-active sshd` — it must return `active`.

---

## Phase 2: Connect Cursor & Install the Build Toolchain

From this point forward, you work directly inside **Cursor** on your main PC.

### 4. Connect Cursor via Remote-SSH

1. Open **Cursor** → Extensions (`Ctrl + Shift + X`) → install **Remote - SSH**.
2. Press `Ctrl + Shift + P` → type **Remote-SSH: Connect to Host**.
3. Enter `YOUR_VM_USERNAME@192.168.x.x`, select **Linux**, and enter your VM password.
4. *Verify:* The bottom-left indicator shows `SSH: 192.168.x.x`, and Cursor's terminal (`Ctrl + ~`) opens your CachyOS shell.

### 5. Install Arch/CachyOS ISO Build Tools

In Cursor's integrated terminal, run:

```bash
sudo pacman -S --needed archiso mkinitcpio-archiso git squashfs-tools grub base-devel
```

* *Verify:* Run `which mkarchiso makepkg repo-add` — all three must return paths in `/usr/bin/`.

### 6. Clone Your Repo & the CachyOS ISO Template

```bash
mkdir -p ~/dev && cd ~/dev
git clone https://github.com/YOUR_USERNAME/Ryojin.git
git clone https://github.com/CachyOS/CachyOS-Live-ISO.git ~/dev/cachyos-iso-template
```

In Cursor, go to **File → Open Folder** and open `/home/YOUR_VM_USERNAME/dev/Ryojin`.

---

## Phase 3: Repo Hygiene (`.gitignore` & `.cursorrules`)

Before writing code, prevent Git from accidentally tracking multi-gigabyte ISOs or compiled packages, and give Cursor strict architectural rules.

### 7. Create `.gitignore`

Create `.gitignore` in the root of `Ryojin/`:

```gitignore
# Compiled packages & local pacman repo
repo/
*.pkg.tar.zst
*.pkg.tar.zst.sig
*.db*
*.files*

# ISO build outputs & temporary work directories
out/
work/
*.iso

# makepkg build artifacts
packages/*/src/
packages/*/pkg/

# Python / Flame AI cache
__pycache__/
*.pyc
.venv/
```

### 8. Create `.cursorrules` (AI Guardrails)

Create `.cursorrules` in the root of `Ryojin/` so Cursor always adheres to the Ryojin OS specification:

```text
You are an Arch Linux / CachyOS systems engineer building Ryojin OS.
Always follow custom_gaming_os_blueprint.md as the single source of truth.

Rules:
1. Never hardcode custom files directly into archiso/airootfs when they belong in a PKGBUILD under packages/.
2. Never run makepkg as root.
3. Flame AI must remain 100% opt-in via Flame.target; when masked, it must consume 0 MB RAM/VRAM.
4. Flame AI must never receive raw shell execution; all privileged actions must go through allowlisted D-Bus/Polkit rules.
5. All bash scripts must start with `#!/usr/bin/env bash` and `set -euo pipefail`.
```

---

## Phase 4: Code, Compile & Test Packages

### 9. Scaffold Your 4 Core Packages with Cursor Agent

Open Cursor Agent (`Ctrl + I`), tag `@custom_gaming_os_blueprint.md`, and build one package at a time:

1. **`packages/ryojin-gaming-env/`:** `99-ryojin-sysctl.conf`, `99-ryojin-env.conf`, `ryojin-scope` wrapper, and `PKGBUILD`.
2. **`packages/ryojin-dualboot-utils/`:** `reboot-to-windows`, Polkit rules, `ryojin-ntfs-compat.service`, and `PKGBUILD`.
3. **`packages/ryojin-hyprland-config/`:** `/etc/skel/.config/hypr/` (tearing, VRR, no blur on fullscreen), Waybar, Rofi, and `PKGBUILD`.
4. **`packages/ryojin-Flame-suite/`:** `Flame.target`, Hyprland IPC VRAM watchdog, D-Bus broker, GTK4 OOBE wizard, and `PKGBUILD`.

### 10. Compile Packages into Your Local Repo (`scripts/build-packages.sh`)

Create and run `scripts/build-packages.sh` (as your normal user, **never** with `sudo`):

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_DIR="$(pwd)/repo"
mkdir -p "$REPO_DIR"

for pkg_dir in packages/*/; do
    echo "==> Building $(basename "$pkg_dir")..."
    (
        cd "$pkg_dir"
        makepkg -sf --noconfirm
        mv *.pkg.tar.zst "$REPO_DIR/"
    )
done

echo "==> Updating ryojin-core repository database..."
repo-add "$REPO_DIR/ryojin-core.db.tar.gz" "$REPO_DIR"/*.pkg.tar.zst
```

* *Verify:* Run `ls repo/` — confirm `ryojin-core.db.tar.gz` and your `.pkg.tar.zst` files are present.

### 11. Test Packages Live on Your Build VM

Before spending 15 minutes compiling an ISO, test your packages directly on the VM:

```bash
sudo pacman -U repo/ryojin-gaming-env-*.pkg.tar.zst
```

* *Verify:* Confirm `/etc/sysctl.d/99-ryojin-gaming.conf` and `/usr/local/bin/ryojin-scope` exist and work as expected.

---

## Phase 5: Customize & Build the Bootable `.iso`

### 12. Copy & Customize the CachyOS ISO Profile

```bash
cp -r ~/dev/cachyos-iso-template/* ~/dev/Ryojin/archiso/
```

Ask Cursor to update these three areas inside `archiso/`:

1. **`pacman.conf`:** Register your local repo at the bottom:

   ```ini
   [ryojin-core]
   SigLevel = Optional TrustAll
   Server = file:///home/YOUR_VM_USERNAME/dev/Ryojin/repo
   ```
2. **`packages_desktop.x86_64`:** Append `hyprland`, `gamescope`, `ryojin-gaming-env`, `ryojin-hyprland-config`, `ryojin-dualboot-utils`, and `ryojin-Flame-suite`.
3. **Branding (`airootfs/etc/calamares/` & `os-release`):** Replace CachyOS logos, wallpapers, and OS name with **Ryojin OS**.

### 13. Compile the ISO

```bash
cd ~/dev/Ryojin/archiso
sudo ./buildiso.sh -p desktop -v -w
```

* *Verify:* Check `ls -lh out/` — you should see a finished `.iso` file (\~2.5–3.5 GB).

---

## Phase 6: Testing (VM & Bare-Metal USB)

### 14. Test in a Clean Second VM

1. Copy the `.iso` from your build VM to your host PC (via `scp` or VMware Shared Folders).
2. Create a **second, blank UEFI VM** in VMware and boot it from your new Ryojin `.iso`.
3. Run through Calamares, reboot, and verify:
   * `cat /etc/os-release` shows **Ryojin OS**.
   * The **Flame OOBE wizard** launches on first login.
   * Selecting **Pure Gaming Mode** masks `Flame.target` with `0 MB` overhead.

### 15. Bare-Metal Testing via Ventoy USB

1. Install **Ventoy** onto a 16 GB+ USB flash drive on your host PC.
2. Copy your `ryojin-*.iso` directly onto the Ventoy USB drive (no flashing tool needed).
3. Reboot your PC, enter your BIOS/UEFI boot menu, select the Ventoy USB, and boot **Ryojin OS** on real hardware to test GPU drivers, VRR, tearing, and `reboot-to-windows`.

---

## Everyday Development Loop

Once Phases 1–5 are set up, your daily workflow is just 3 commands:

1. **Edit with Cursor:** Ask Cursor Agent to modify a config, script, or Flame feature.
2. **Rebuild packages (\~10s):** `./scripts/build-packages.sh`
3. **Rebuild ISO (when ready for a release):** `cd archiso && sudo ./buildiso.sh -p desktop -v -w`
4. **Publish:** Push code changes with `git push`, and upload finished `.iso` files to **GitHub Releases**.