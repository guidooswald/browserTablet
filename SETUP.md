# Lenovo Yoga Tablet 2 1051F — Debian 13 (Trixie) + labwc Setup Guide

Complete instructions to turn a **Lenovo Yoga Tablet 2 1051F** into a fast, touch-only media/browser appliance running **Debian 13 (Trixie) minimal `amd64`** and **`labwc` (Wayland)**, booting directly into a fullscreen-like browser with an oversized touch control bar and an on-screen keyboard.

> **Note:** The custom HTML start page (`startpage/index.html`) with large tiles for Sunrise TV, Zattoo, Prime Video, Amazon Music, ARD Mediathek, ZDF Mediathek, Play SRF, etc. will be added to this repository in the next step.

---

## Hardware & Architecture Overview

| Component | 1051F Specification & Linux Implication |
|---|---|
| **CPU** | Intel Atom Z3745 (Bay Trail-T, 4 cores, **64-bit capable**) |
| **Firmware** | **32-bit UEFI (`IA32`)** — requires `bootia32.efi` on the installer USB and `grub-efi-ia32` on disk |
| **RAM** | **2 GB soldered LPDDR3** — requires lightweight Wayland (`labwc`) + `zram` swap |
| **Storage** | **32 GB eMMC** — minimal install, no heavy disk swap, capped journal logs |
| **Display** | 10.1" IPS **1920×1200** — **1.5× Wayland scaling** gives crisp, finger-friendly 1280×800 logical layout |
| **GPU / Video** | Intel Gen 7 HD Graphics — hardware H.264 decode requires legacy **`i965-va-driver`** (`LIBVA_DRIVER_NAME=i965`), **not** `intel-media-va-driver` (`iHD`) |
| **Audio** | Wolfson **WM5102** over SPI + Intel SST (`bytcr-wm5102`) + Broadcom **BCM4324B3** Wi-Fi/BT |

### Why 64-bit (`amd64`) Debian on 32-bit UEFI?
Widevine DRM (required by **Prime Video, Sunrise TV, Zattoo, Amazon Music**) is **64-bit only** on Linux. You must install **Debian `amd64`** booted via a **32-bit UEFI bootloader**.

### What You Need Before Starting
- A **Micro-USB OTG adapter + any standard USB hub** (with the tablet charged to 100%), or a **powered Micro-USB OTG hub** (the 1051F has only a single Micro-USB port)
- A temporary **USB keyboard** (and optionally a USB mouse)
- A **USB flash drive** (≥ 4 GB for a single OS, or ≥ 16 GB for a multi-OS Ventoy stick)
- *Optional:* a USB Ethernet adapter (handy during netinst if Wi-Fi needs extra setup, though Debian 13 includes `non-free-firmware`)

---

## Step 1: Create a 32-bit UEFI Bootable USB for Debian 13 (`amd64`)

### Option A (Recommended): Multi-OS Bootable USB with Ventoy (Windows 11)
**Ventoy** lets you copy multiple OS `.iso` files onto a single USB flash drive and pick which one to boot from a menu at startup. Since v1.0.30+, Ventoy includes **32-bit UEFI (`BOOTIA32.EFI`)** support out of the box, so you do not have to inject `bootia32.efi` manually.

1. Download the latest Windows release (`ventoy-*-windows.zip`) from [ventoy.net](https://www.ventoy.net/en/download.html) (or the official GitHub `ventoy/Ventoy` releases) and extract the ZIP archive.
2. Plug in your USB flash drive (≥ 16 GB recommended for multiple ISOs) and run **`Ventoy2Disk.exe`** as Administrator.
3. Before installing, check the top **Option** menu in Ventoy2Disk:
   - **Option → Partition Style:** select **`GPT`** *(recommended for UEFI; if the tablet's UEFI fails to recognize the drive, re-run with **`MBR`**)*.
   - **Option → Secure Boot Support:** **uncheck** *(since you will disable Secure Boot in Step 2, leaving this unchecked avoids extra key-enrollment prompts)*.
4. Select your USB drive under **Device**, click **Install**, and confirm the warning that all data on the USB drive will be erased. Ventoy creates a small hidden `VTOYEFI` FAT partition (containing both `BOOTIA32.EFI` and `BOOTX64.EFI`) and formats the remaining space as a normal `Ventoy` volume.
5. Download your `.iso` files and **drag-and-drop (copy) them directly onto the `Ventoy` drive** in Windows 11 File Explorer—no extraction needed (avoid spaces or special characters in filenames). Recommended ISOs to put on the stick:
   - **Debian 13 (`amd64` netinst)** — the target minimal OS (`debian-13.*-amd64-netinst.iso`) from [debian.org](https://www.debian.org/distrib/netinst)
   - **Fedora Live (`x86_64`)** — handy live environment to test 1051F Wi-Fi, touchscreen, and WM5102 audio before wiping Windows
   - **Clonezilla Live (`amd64`)** or **GParted Live (`amd64`)** — optional full backup/partitioning of the factory Windows eMMC before installing Linux
   - **Bliss OS (`x86_64`)** — optional Android-x86 alternative to test
6. Safely eject the USB drive from Windows 11.
7. **Selecting an OS on the tablet:** Boot from the USB drive (Step 2) → Ventoy's boot menu appears via 32-bit UEFI → use the arrow keys to highlight an ISO → press **Enter** → choose **Boot in normal mode**.

> **1051F / 32-bit UEFI Caveats with Ventoy:**
> - Always choose **Boot in normal mode**; Ventoy's **GRUB2 mode** often fails when launching 64-bit Linux ISOs on 32-bit UEFI firmware.
> - If a specific ISO refuses to boot via Ventoy on the 1051F's finicky Bay Trail UEFI, fall back to **Option B** below.
> - A **64-bit Windows 11 ISO** cannot boot on the 1051F itself because of its 32-bit UEFI firmware (the tablet can only boot 64-bit Linux ISOs or 32-bit Windows media).

### Option B (Fallback): Single-OS USB for Debian 13 (Rufus / Manual `bootia32.efi`)
1. Download the official **Debian 13 (Trixie) `amd64` netinst ISO** (`debian-13.*-amd64-netinst.iso`) from [debian.org](https://www.debian.org/distrib/netinst). Official Debian ISOs already include `non-free-firmware`.
2. **Do NOT write the USB in raw `dd` mode** if you need to add `bootia32.efi`—an ISO9660 filesystem written with `dd` is read-only. Instead, create a writable **GPT + FAT32** USB stick:
   - **On Windows (Rufus):** Select your USB drive and the Debian `amd64` netinst ISO, set **Partition scheme** to `GPT`, **Target system** to `UEFI (non CSM)`, **File system** to `FAT32`, and when prompted choose **Write in ISO Image mode** (*not* DD Image mode).
   - **On Linux:** Format the USB drive with a GPT partition table and one `FAT32` (`EFI System` / `fat32`) partition, then copy/extract the full contents of the ISO onto it (`7z x debian-*.iso -o/mnt/usb`).
3. Check `\EFI\BOOT\` on the USB drive. You will see `bootx64.efi`. If `bootia32.efi` is **not** already present, add a `bootia32.efi` binary into `\EFI\BOOT\bootia32.efi` alongside `bootx64.efi`.
   - **Where to get `bootia32.efi`:**
     - Extract `/EFI/BOOT/BOOTIA32.EFI` from a modern **Fedora `x86_64` ISO** (Fedora includes it out of the box), **or**
     - On an existing Debian/Ubuntu machine, install `grub-efi-ia32-bin` and build/copy `/usr/lib/grub/i386-efi-signed/gcdia32.efi.signed` (or generate one with `grub-mkimage -O i386-efi`), **or**
     - Grab a prebuilt Bay Trail `bootia32.efi` from a well-known GitHub repo such as `hirotakaster/baytail-bootia32.efi` or `lamadotcare/bootia32-efi`.

---

## Step 2: UEFI Settings & Minimal Debian 13 Installation

1. **Power off the tablet completely.**
2. Connect your powered OTG hub with the USB drive and USB keyboard attached.
3. Enter the **Novo Menu** (UEFI / Boot Menu) using either method:
   - **Cold boot:** Press and hold **Power + Volume Up (+)** simultaneously until the Lenovo logo / Novo Menu appears (use Volume Up/Down to highlight, Power or USB keyboard to select **BIOS Setup** or **Boot Menu**).
   - **From Windows:** Go to **Settings → Update & Security → Recovery → Advanced startup → Restart now**, then **Troubleshoot → Advanced options → UEFI Firmware Settings → Restart**.
4. In **BIOS Setup** (`Configuration` tab):
   - Set **Secure Boot** to **Off** (`Secure Boot Status` will update after you save and reboot).
   - Press **F10** (or go to **Exit → Exit Saving Changes**) to save and reboot, then re-open the **Novo Menu** (**Power + Volume Up (+)**) and select your USB drive under **Boot Menu**.
   - *(Note: The 1051F's minimal BIOS has no Fast Boot or USB Boot toggle—USB booting is always active.)*
5. **Run the Debian Installer** (`Install` or `Graphical install`, 64-bit):
   - **Missing Broadcom Wi-Fi firmware prompt:** When asked for `brcm/brcmfmac43241b4-sdio.LENOVO-60073.*` / `.txt`, select **No** (`Nein`). If Wi-Fi does not appear on the next screen, press `Ctrl+Alt+F2` (`Enter`) to open a shell, copy/link the NVRAM file (`/sys/firmware/efi/efivars/nvram-*` or `"brcmfmac43241b4-sdio.Intel Corp.-VALLEYVIEW C0 PLATFORM.txt"`) to `/lib/firmware/brcm/brcmfmac43241b4-sdio.txt`, run `modprobe -r brcmfmac && modprobe brcmfmac`, and press `Ctrl+Alt+F5` to return to the installer (or finish install via USB Ethernet).
   - **User account:** Create a regular user named **`tablet`** (all paths below assume `/home/tablet`). *(Tip: leave the **root password blank** so the installer configures `sudo` for `tablet` automatically. If you do set a root password, run `su -`, `apt update && apt install -y sudo`, `usermod -aG sudo tablet`, then log out and back in.)*
   - **Partitioning (32 GB eMMC):** Choose **Guided - use entire disk** on the internal eMMC (`mmcblk*`), **or** use manual partitioning to create:
     1. `512 MB` **EFI System Partition** (FAT32)
     2. Remainder of disk as **`ext4`** mounted at `/` (skip disk swap or keep it small, e.g. `512 MB`, because **`zram`** will handle swap in RAM without wearing out the eMMC).
   - **Software selection (`tasksel`):** **Uncheck ALL desktop environments** (`Debian desktop environment`, `GNOME`, etc.). Select **ONLY**:
     - `SSH server`
     - `standard system utilities`
6. Finish the installation and reboot.

### If the Tablet Fails to Boot After Installation (32-bit UEFI / NVRAM Recovery)
Many Bay Trail tablets have buggy UEFI NVRAM that ignores `efibootmgr` entries, or the installer may not write the fallback `IA32` EFI path. If it boots into a UEFI shell or says no boot device was found:

1. Boot the Debian USB again → **Advanced options → Rescue mode**.
2. Choose your installed root partition (`/`), mount `/boot/efi` when prompted, and open a shell in the target system.
3. Install 32-bit GRUB onto the removable/fallback EFI path without touching NVRAM:
   ```bash
   apt update
   apt install -y grub-efi-ia32
   grub-install --target=i386-efi --removable --no-nvram
   update-grub
   exit
   ```
4. Reboot—the firmware will now load `/EFI/BOOT/BOOTIA32.EFI` from the internal eMMC automatically.

---

## Step 3: System Tuning (Firmware, Audio, VA-API, `zram`, eMMC Wear)

From here on, it is much easier to run commands from your main computer over SSH:
```bash
ssh tablet@<tablet-ip>
```
*(Optional: install `avahi-daemon` on the tablet—`sudo apt install -y avahi-daemon`—so you can connect via **`ssh tablet@lenovo-yoga-tab.local`** instead of looking up its IP.)*

### 3.1 Enable `contrib`, `non-free`, and `non-free-firmware`
Check `/etc/apt/sources.list.d/debian.sources` (or `/etc/apt/sources.list`) and ensure `Components` / `deb` lines include all four components (`main contrib non-free non-free-firmware`) so Broadcom/Intel firmware and optional shader codecs are available. For `/etc/apt/sources.list`:
```bash
sudo sed -i.bak 's/main non-free-firmware$/main contrib non-free non-free-firmware/' /etc/apt/sources.list
```

### 3.2 Install Firmware, PipeWire Audio, Bay Trail VA-API & `zram`
```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y \
  firmware-linux firmware-brcm80211 firmware-intel-sound \
  alsa-ucm-conf alsa-utils pipewire-audio wireplumber \
  i965-va-driver vainfo mesa-va-drivers \
  systemd-zram-generator \
  network-manager curl git ca-certificates
```
- *Optional:* If `non-free` is enabled, you can also install `i965-va-driver-shaders` for extra VA-API shader support.
- **Do NOT install `intel-media-va-driver` (`iHD`)**—Bay Trail is Intel Gen 7 and requires `i965-va-driver`.

### 3.3 Configure `zram` Swap (Crucial for 2 GB RAM)
Create `/etc/systemd/zram-generator.conf`:
```bash
sudo tee /etc/systemd/zram-generator.conf >/dev/null <<'EOF'
[zram0]
zram-size = ram
compression-algorithm = zstd
swap-priority = 100
EOF
```

Tune VM/swap parameters for `zram` in `/etc/sysctl.d/99-tablet-zram.conf`:
```bash
sudo tee /etc/sysctl.d/99-tablet-zram.conf >/dev/null <<'EOF'
vm.swappiness = 180
vm.watermark_boost_factor = 0
vm.watermark_scale_factor = 125
vm.page-cluster = 0
EOF
```

Apply and verify `zram` (on Debian, `zramctl` and `swapon` live in `/usr/sbin`, so use `sudo`):
```bash
sudo systemctl daemon-reload
sudo systemctl start systemd-zram-setup@zram0
sudo sysctl --system
sudo zramctl
sudo swapon --show
```

### 3.4 Force `i965` VA-API & Wayland for Firefox Globally
Add to `/etc/environment`:
```bash
sudo tee -a /etc/environment >/dev/null <<'EOF'
LIBVA_DRIVER_NAME=i965
MOZ_ENABLE_WAYLAND=1
EOF
```

Verify hardware video decode support (re-login or pass the env var directly):
```bash
LIBVA_DRIVER_NAME=i965 vainfo
```
Confirm the output loads **`i965_drv_video.so`** and lists **`VAProfileH264... : VAEntrypointVLD`**.

### 3.5 Hardware Permissions & eMMC Wear Reduction
1. Add `tablet` to hardware groups so `brightnessctl`, audio, and GPU/input access work without `sudo`:
   ```bash
   sudo usermod -aG video,audio,input,render tablet
   ```
2. Cap systemd journal size on the 32 GB eMMC:
   ```bash
   sudo mkdir -p /etc/systemd/journald.conf.d
   sudo tee /etc/systemd/journald.conf.d/size.conf >/dev/null <<'EOF'
   [Journal]
   SystemMaxUse=50M
   EOF
   ```
3. In `/etc/fstab`, add `noatime` to the `/` (`ext4`) mount options to minimize unnecessary flash writes, then reload systemd and verify:
   ```bash
   sudo systemctl daemon-reload
   sudo mount -o remount /
   findmnt -no OPTIONS /
   ```
4. *(Optional stability tweak)* If your tablet ever freezes when idle or waking from sleep, edit `/etc/default/grub`, append `intel_idle.max_cstate=1` to `GRUB_CMDLINE_LINUX_DEFAULT`, and run `sudo update-grub`.
5. **Disable Wi-Fi power saving** (prevents latency spikes and audio/video dropouts on `brcmfmac` / BCM43241B4, especially on distant APs):
   ```bash
   sudo tee /etc/network/if-up.d/wifi-no-powersave >/dev/null <<'EOF'
   #!/bin/sh
   if [ "$IFACE" = "wlan0" ]; then
     /usr/sbin/iw dev wlan0 set power_save off || true
   fi
   EOF
   sudo chmod +x /etc/network/if-up.d/wifi-no-powersave
   sudo /usr/sbin/iw dev wlan0 set power_save off
   /usr/sbin/iw dev wlan0 get power_save
   ```
   *(If you use NetworkManager instead of `ifupdown`, set `wifi.powersave = 2` in `/etc/NetworkManager/conf.d/default-wifi-powersave-on.conf`.)*

---

## Step 4: Install Wayland Stack (`labwc`, `waybar`, `wvkbd`) & Browser

Install the Wayland compositor, panel, on-screen keyboard, and utilities.  
*(Do **not** install `seatd`—Debian uses `systemd-logind` for `labwc` seat management out of the box.)*

```bash
sudo apt install -y \
  labwc waybar foot wvkbd wtype wlr-randr brightnessctl \
  swayidle xdg-desktop-portal xdg-desktop-portal-wlr \
  fonts-noto fonts-noto-color-emoji fonts-font-awesome
```

Now pick your browser (**Option A: Firefox ESR** is recommended first for best touch scrolling and Bay Trail VA-API; **Option B: Google Chrome** is the best fallback if any Swiss streaming site rejects Firefox's DRM/User-Agent).

### Option A: Firefox ESR (Recommended Default)
```bash
sudo apt install -y firefox-esr
```
Launch Firefox once inside your Wayland session (Step 5/6) and apply these settings:
1. **Enable Widevine DRM:** *Settings → General → Digital Rights Management (DRM) Content* → check **Play DRM-controlled content**.
2. **Enable VA-API & Touch Density (`about:config`):**
   - `media.ffmpeg.vaapi.enabled` = `true`
   - `media.hardware-video-decoding.enabled` = `true`
   - `widget.dmabuf.enabled` = `true`
   - `browser.uidensity` = `2` *(Touch UI density)*
   - `toolkit.legacyUserProfileCustomizations.stylesheets` = `true` *(if using `userChrome.css` below)*
3. **Set Homepage & Default New Tab Page:**
   - In *Settings → Home → Homepage and new windows*, set Custom URL to `file:///home/tablet/browserTablet/startpage/index.html`.
   - Firefox ignores custom `file://` URLs for **New Tabs** in Settings, so configure Firefox AutoConfig to open your start page on every new tab:
     ```bash
     sudo tee /usr/lib/firefox-esr/defaults/pref/autoconfig.js >/dev/null <<'EOF'
     //
     pref("general.config.filename", "autoconfig.cfg");
     pref("general.config.obscure_value", 0);
     pref("general.config.sandbox_enabled", false);
     EOF

     sudo tee /usr/lib/firefox-esr/autoconfig.cfg >/dev/null <<'EOF'
     //
     ChromeUtils.importESModule("resource:///modules/AboutNewTab.sys.mjs").AboutNewTab.newTabURL = "file:///home/tablet/browserTablet/startpage/index.html";
     EOF
     ```
4. **Install Extensions:**
   - **enhanced-h264ify** — open its settings and **block VP9 and AV1** so streams stay on H.264 (hardware-decoded on the Atom Z3745).
   - **uBlock Origin** — cuts heavy ad/tracker scripts on 2 GB RAM.
5. *(Optional)* Maximize video space with a **single-row dark minimal UI** (`chrome/userChrome.css` in `~/.mozilla/firefox/<profile>/`) combining tabs (full width left) and a compact URL bar (right) onto one 40 px row while hiding `#toolbar-menubar`, bookmarks bar, and redundant buttons already provided by Waybar:
   ```css
   #toolbar-menubar, #PersonalToolbar, #notifications-toolbar,
   #firefox-view-button, #alltabs-button,
   .titlebar-buttonbox-container, .titlebar-spacer,
   #back-button, #forward-button, #reload-button, #stop-button,
   #stop-reload-button, #home-button, #fxa-toolbar-menu-button,
   #unified-extensions-button, #library-button, #sidebar-button,
   #page-action-buttons, #vertical-spacer {
     display: none !important;
   }
   #navigator-toolbox {
     display: flex !important; flex-direction: row !important; flex-wrap: nowrap !important;
     align-items: center !important; width: 100% !important;
     height: 40px !important; min-height: 40px !important; max-height: 40px !important;
     background: #14161b !important; border-bottom: 1px solid #2a2f3a !important;
   }
   #TabsToolbar {
     order: 1 !important; flex: 1 1 0% !important; min-width: 0 !important;
     margin: 0 !important; padding: 0 !important;
     height: 40px !important; min-height: 40px !important; background: #14161b !important;
   }
   #TabsToolbar-customization-target { min-width: 0 !important; width: 100% !important; }
   .tabbrowser-tab { min-height: 36px !important; max-height: 38px !important; }
   #nav-bar {
     order: 2 !important; flex: 0 0 300px !important; width: 300px !important; max-width: 300px !important;
     min-width: 0 !important; height: 40px !important; min-height: 40px !important;
     margin: 0 !important; padding: 0 4px !important; border: none !important; background: #14161b !important;
   }
   #nav-bar-customization-target { min-width: 0 !important; flex: 1 1 auto !important; }
   #urlbar-container { min-height: 32px !important; min-width: 0 !important; margin-block: 2px !important; }
   #urlbar { min-height: 32px !important; font-size: 14px !important; }
   ```
   And in `user.js` in the same profile folder, disable `about:sessionrestore` after poweroff and force dark mode:
   ```js
   user_pref("browser.sessionstore.resume_from_crash", false);
   user_pref("browser.sessionstore.max_resumed_crashes", 0);
   user_pref("toolkit.startup.max_resumed_crashes", -1);
   user_pref("ui.systemUsesDarkTheme", 1);
   user_pref("layout.css.prefers-color-scheme.content-override", 0);
   user_pref("browser.theme.content-theme", 0);
   user_pref("browser.theme.toolbar-theme", 0);
   user_pref("extensions.activeThemeID", "firefox-compact-dark@mozilla.org");
   ```

### Option B: Google Chrome (Best Fallback for Picky Sunrise TV / Zattoo DRM)
```bash
curl -LO https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome-stable_current_amd64.deb
rm google-chrome-stable_current_amd64.deb
```
1. Open `chrome://flags/#top-chrome-touch-ui`, set **Touch UI Layout** to **Enabled**, and relaunch.
2. Set *On startup → Open a specific page* and *Home button* to `file:///home/tablet/browserTablet/startpage/index.html`.
3. Install **enhanced-h264ify** (block VP9 & AV1) and **uBlock Origin**.
4. Use the Chrome launch flags in `autostart` (shown in Step 5.3) for Wayland, touch events, and VA-API.
5. Optional Chrome Enterprise Policy (`/etc/opt/chrome/policies/managed/tablet.json`) so you can sign in with your Google Account and sync **Passwords** while blocking sync for settings, extensions, bookmarks, themes, and tabs:
   ```bash
   sudo mkdir -p /etc/opt/chrome/policies/managed
   sudo tee /etc/opt/chrome/policies/managed/tablet.json >/dev/null <<'EOF'
   {
     "HomepageLocation": "file:///home/tablet/browserTablet/startpage/index.html",
     "HomepageIsNewTabPage": false,
     "NewTabPageLocation": "file:///home/tablet/browserTablet/startpage/index.html",
     "ShowHomeButton": true,
     "RestoreOnStartup": 4,
     "RestoreOnStartupURLs": [
       "file:///home/tablet/browserTablet/startpage/index.html"
     ],
     "SyncTypesListDisabled": [
       "apps",
       "bookmarks",
       "extensions",
       "preferences",
       "readingList",
       "tabs",
       "themes",
       "typedUrls",
       "wifiConfigurations"
     ],
     "ExtensionInstallForcelist": [
       "omkfmpieigblcllmkgbflkikinpkodlk;https://clients2.google.com/service/update2/crx"
     ]
   }
   EOF
   ```

---

## Step 5: Configure `labwc`, Oversized Touch `waybar` & On-Screen Keyboard

Create the config directories as user `tablet`:
```bash
mkdir -p ~/.config/labwc ~/.config/waybar
```

### 5.1 `~/.config/labwc/environment`
```bash
cat > ~/.config/labwc/environment <<'EOF'
LIBVA_DRIVER_NAME=i965
MOZ_ENABLE_WAYLAND=1
EOF
```

### 5.2 `~/.config/labwc/rc.xml`
This strips window titlebars and maximizes every window (keeping the top touch bar permanently accessible, while HTML5 video fullscreen still covers the entire screen) and adds a couple of fallback keyboard shortcuts for when a USB keyboard is attached:
```bash
cat > ~/.config/labwc/rc.xml <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<labwc_config>

  <windowRules>
    <windowRule identifier="*" serverDecoration="no">
      <action name="Maximize" />
    </windowRule>
  </windowRules>

  <keyboard>
    <default />
    <keybind key="A-F4">
      <action name="Close" />
    </keybind>
    <keybind key="W-r">
      <action name="Reconfigure" />
    </keybind>
  </keyboard>

</labwc_config>
EOF
```

### 5.3 `~/.config/labwc/autostart`
Sets **1.5× display scaling** on the internal panel, starts **Waybar**, sets up idle power saving (`swayidle`, which automatically pauses while a Wayland browser plays fullscreen/inhibited video), and launches the browser in a lightweight respawn loop pointing to the local HTML start page:

```bash
cat > ~/.config/labwc/autostart <<'EOF'
#!/bin/sh

# 1. Scale the 1920x1200 panel to 1.5x (1280x800 logical) for finger-friendly UI.
#    Run `wlr-randr` to check your exact output name (usually DSI-1 or eDP-1)
#    and add `--transform 90|180|270` if the display boots rotated.
OUTPUT=$(wlr-randr | awk '/^[^ ]/{print $1; exit}')
if [ -n "$OUTPUT" ]; then
  wlr-randr --output "$OUTPUT" --scale 1.5
fi

# 2. Launch oversized touch bar (avoid duplicates if autostart is re-run)
pgrep -x waybar >/dev/null || waybar >/dev/null 2>&1 &

# 3. Screen off on idle (automatically inhibited during video playback; avoid S3 `systemctl suspend` on Bay Trail as it often fails to wake)
pgrep -x swayidle >/dev/null || swayidle -w \
  timeout 600 'wlopm --off "*" 2>/dev/null || true' &

# 4. Launch browser pointing to the local HTML start page (respawns if closed; flock prevents duplicate loops)
START_URL="file:///home/tablet/browserTablet/startpage/index.html"

(
  exec 9>/tmp/tablet-browser-loop.lock
  flock -n 9 || exit 0

  while true; do
    if command -v firefox-esr >/dev/null 2>&1; then
      MOZ_ENABLE_WAYLAND=1 firefox-esr -P tablet "$START_URL"
    elif command -v google-chrome-stable >/dev/null 2>&1; then
      google-chrome-stable \
        --user-data-dir=/home/tablet/.config/google-chrome-tablet \
        --ozone-platform-hint=wayland \
        --touch-events=enabled \
        --top-chrome-touch-ui=enabled \
        --ignore-gpu-blocklist \
        --enable-features=VaapiVideoDecoder,AcceleratedVideoDecodeLinuxGL,VaapiIgnoreDriverChecks \
        --use-gl=angle --use-angle=gl \
        "$START_URL"
    fi

    sleep 2
  done
) >/dev/null 2>&1 &
EOF
chmod +x ~/.config/labwc/autostart
```

### 5.4 `~/.config/waybar/config.jsonc`
Top-mounted **52 px** touch bar (placed at the top so `wvkbd-mobintl` rising from the bottom never covers your navigation buttons):
```bash
cat > ~/.config/waybar/config.jsonc <<'EOF'
{
  "layer": "top",
  "position": "top",
  "height": 52,
  "spacing": 6,

  "modules-left": [
    "custom/home",
    "custom/back",
    "custom/reload",
    "custom/fullscreen",
    "custom/keyboard"
  ],

  "modules-right": [
    "cpu",
    "custom/bt",
    "custom/vol-down",
    "pulseaudio",
    "custom/vol-up",
    "custom/bright-down",
    "custom/bright-up",
    "network",
    "battery",
    "clock",
    "custom/sleep"
  ],

  "custom/home": {
    "format": "⌂ Home",
    "tooltip": false,
    "on-click": "sh -c 'if pgrep -x firefox-esr >/dev/null || pgrep -x chrome >/dev/null; then wtype -M alt -k Home -m alt; elif command -v firefox-esr >/dev/null; then MOZ_ENABLE_WAYLAND=1 firefox-esr -P tablet file:///home/tablet/browserTablet/startpage/index.html >/dev/null 2>&1 & else google-chrome-stable --user-data-dir=/home/tablet/.config/google-chrome-tablet --ozone-platform-hint=wayland --touch-events=enabled --top-chrome-touch-ui=enabled --ignore-gpu-blocklist --enable-features=VaapiVideoDecoder,AcceleratedVideoDecodeLinuxGL,VaapiIgnoreDriverChecks --use-gl=angle --use-angle=gl file:///home/tablet/browserTablet/startpage/index.html >/dev/null 2>&1 & fi'"
  },
  "custom/back": {
    "format": "◀ Back",
    "tooltip": false,
    "on-click": "sh -c 'sleep 0.1 && wtype -M alt -k Left -m alt'"
  },
  "custom/reload": {
    "format": "↻",
    "tooltip": false,
    "on-click": "wtype -k F5"
  },
  "custom/fullscreen": {
    "format": "⛶ Full",
    "tooltip": false,
    "on-click": "sh -c 'sleep 0.1 && wtype -k f'"
  },
  "custom/keyboard": {
    "format": "⌨ Keys",
    "tooltip": false,
    "on-click": "sh -c 'pkill -x wvkbd-mobintl || wvkbd-mobintl -L 280 &'"
  },

  "cpu": {
    "interval": 2,
    "format": "CPU {usage}% {icon0}{icon1}{icon2}{icon3}",
    "format-icons": ["▁", "▂", "▃", "▄", "▅", "▆", "▇", "█"],
    "states": { "warning": 60, "critical": 85 },
    "tooltip": false,
    "on-click": "/home/tablet/.local/bin/open-logs"
  },
  "custom/bt": {
    "exec": "/home/tablet/.local/bin/bt-status",
    "return-type": "json",
    "interval": 4,
    "signal": 9,
    "tooltip": false,
    "on-click": "/home/tablet/.local/bin/bt-connect"
  },

  "custom/vol-down": {
    "format": "🔉−",
    "tooltip": false,
    "on-click": "wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-"
  },
  "pulseaudio": {
    "format": "{icon} {volume}%",
    "format-muted": "🔇 Muted",
    "format-icons": { "default": ["🔈", "🔉", "🔊"] },
    "tooltip": false,
    "on-click": "wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle"
  },
  "custom/vol-up": {
    "format": "🔊+",
    "tooltip": false,
    "on-click": "wpctl set-volume -l 1.0 @DEFAULT_AUDIO_SINK@ 5%+"
  },

  "custom/bright-down": {
    "format": "☀−",
    "tooltip": false,
    "on-click": "brightnessctl set 10%-"
  },
  "custom/bright-up": {
    "format": "☀+",
    "tooltip": false,
    "on-click": "brightnessctl set +10%"
  },

  "network": {
    "format-wifi": "📶 {signalStrength}%",
    "format-ethernet": "🖧 LAN",
    "format-disconnected": "⚠ No Wi-Fi",
    "tooltip": false,
    "on-click": "/home/tablet/.local/bin/open-wifi"
  },
  "battery": {
    "states": { "warning": 25, "critical": 12 },
    "format": "{icon} {capacity}%",
    "format-charging": "⚡ {capacity}%",
    "format-icons": ["🪫", "🔋", "🔋", "🔋", "🔋"],
    "tooltip": false
  },
  "clock": {
    "format": "{:%H:%M}",
    "tooltip": false,
    "on-click": "/home/tablet/.local/bin/system-update"
  },
  "custom/sleep": {
    "format": "⏻ Off",
    "tooltip": false,
    "on-click": "sudo -n /usr/bin/systemctl poweroff"
  }
}
EOF
```

### 5.5 Passwordless Shutdown & Update (`sudoers`) & Firefox Bookmarks Bar
Allow the `tablet` user to shut down (or reboot) from Waybar's **`⏻ Off`** button without a password prompt, read full system/shutdown logs in the **Logs** viewer without `sudo`, and run a visible `apt-get` update in `foot` by tapping the **clock** in Waybar:
```bash
echo 'tablet ALL=(root) NOPASSWD: /usr/bin/systemctl poweroff, /usr/bin/systemctl reboot' | sudo tee /etc/sudoers.d/tablet-power >/dev/null
sudo chmod 0440 /etc/sudoers.d/tablet-power
echo 'tablet ALL=(root) NOPASSWD: SETENV: /usr/bin/apt-get' | sudo tee /etc/sudoers.d/tablet-update >/dev/null
sudo chmod 0440 /etc/sudoers.d/tablet-update
sudo usermod -aG adm,systemd-journal tablet

mkdir -p ~/.local/bin
cat > ~/.local/bin/system-update <<'EOF'
#!/bin/sh
exec 9>/tmp/tablet-update.lock
flock -n 9 || exit 0

exec foot -f "monospace:size=14" -T "System Update" sh -c '
  set -u
  echo "=== Checking for updates ==="
  sudo -n /usr/bin/apt-get update
  echo ""
  echo "=== Upgrading packages (kernel held) ==="
  sudo -n DEBIAN_FRONTEND=noninteractive /usr/bin/apt-get -y \
    -o Dpkg::Options::="--force-confdef" \
    -o Dpkg::Options::="--force-confold" \
    full-upgrade
  rc=$?
  echo ""
  if [ "$rc" -eq 0 ]; then
    echo "=== Update complete! Closing in 10 seconds... ==="
  else
    echo "=== Update failed (exit $rc). Closing in 20 seconds... ==="
    sleep 10
  fi
  sleep 10
'
EOF
chmod +x ~/.local/bin/system-update
```

Show the Firefox Bookmarks Toolbar with all start-page shortcuts directly on the bar via `/usr/share/firefox-esr/distribution/policies.json`:
```bash
sudo mkdir -p /usr/share/firefox-esr/distribution
sudo tee /usr/share/firefox-esr/distribution/policies.json >/dev/null <<'EOF'
{
  "policies": {
    "DisplayBookmarksToolbar": "always",
    "Bookmarks": [
      { "Title": "Home", "URL": "file:///home/tablet/browserTablet/startpage/index.html", "Placement": "toolbar" },
      { "Title": "Zattoo", "URL": "https://zattoo.com", "Placement": "toolbar" },
      { "Title": "Sunrise TV", "URL": "https://www.sunrisetv.ch", "Placement": "toolbar" },
      { "Title": "Prime Video", "URL": "https://www.primevideo.com", "Placement": "toolbar" },
      { "Title": "Apple TV", "URL": "https://tv.apple.com", "Placement": "toolbar" },
      { "Title": "Disney+", "URL": "https://www.disneyplus.com", "Placement": "toolbar" },
      { "Title": "ARD", "URL": "https://www.ardmediathek.de", "Placement": "toolbar" },
      { "Title": "ZDF", "URL": "https://www.zdf.de", "Placement": "toolbar" },
      { "Title": "Play SRF", "URL": "https://www.srf.ch/play", "Placement": "toolbar" },
      { "Title": "Amazon Music", "URL": "https://music.amazon.com", "Placement": "toolbar" },
      { "Title": "Gemini", "URL": "https://gemini.google.com", "Placement": "toolbar" }
    ]
  }
}
EOF
```

### 5.6 `~/.config/waybar/style.css`
```bash
cat > ~/.config/waybar/style.css <<'EOF'
* {
  font-family: "Noto Sans", "Font Awesome 6 Free", sans-serif;
  font-size: 16px;
  font-weight: 600;
  border: none;
  border-radius: 0;
  min-height: 0;
}

window#waybar {
  background: #14161b;
  color: #f1f5f9;
  border-bottom: 1px solid #2a2f3a;
}

#custom-home,
#custom-back,
#custom-reload,
#custom-fullscreen,
#custom-keyboard,
#cpu,
#custom-bt,
#custom-vol-down,
#pulseaudio,
#custom-vol-up,
#custom-bright-down,
#custom-bright-up,
#network,
#battery,
#clock,
#custom-sleep {
  background: #232833;
  color: #f1f5f9;
  padding: 6px 10px;
  margin: 5px 2px;
  border-radius: 10px;
}

#custom-home {
  background: #2563eb;
  color: #ffffff;
}

#custom-keyboard {
  background: #334155;
}

#custom-sleep {
  background: #7f1d1d;
  color: #fee2e2;
  margin-right: 6px;
}

#pulseaudio.muted {
  background: #475569;
  color: #cbd5e1;
}

#battery.warning {
  background: #b45309;
  color: #fffbeb;
}

#battery.critical {
  background: #b91c1c;
  color: #ffffff;
}

#network.disconnected {
  background: #991b1b;
}

#cpu.warning {
  background: #b45309;
  color: #fffbeb;
}

#cpu.critical {
  background: #b91c1c;
  color: #ffffff;
}

#custom-bt.connected {
  background: #2563eb;
  color: #ffffff;
}
EOF
```

---

## Step 6: Boot Directly into `labwc` & Browser (Auto-Login)

### 6.1 Enable TTY1 Auto-Login for User `tablet`
```bash
sudo mkdir -p /etc/systemd/system/getty@tty1.service.d
sudo tee /etc/systemd/system/getty@tty1.service.d/autologin.conf >/dev/null <<'EOF'
[Service]
ExecStart=
ExecStart=-/sbin/agetty --autologin tablet --noclear %I $TERM
EOF
```

### 6.2 Auto-Start `labwc` on TTY1 Login
Add this to `/home/tablet/.bash_profile`:
```bash
cat > ~/.bash_profile <<'EOF'
[ -f ~/.profile ] && . ~/.profile

if [ -z "$WAYLAND_DISPLAY" ] && [ "$(tty)" = "/dev/tty1" ]; then
  exec labwc
fi
EOF
```

Reboot to test:
```bash
sudo reboot
```

### Maintenance Access Later
- **Remote (recommended):** `ssh tablet@<tablet-ip>`
- **Local:** Plug in a USB keyboard and press **`Ctrl+Alt+F2`** to switch to TTY2 for a text login shell.

---

## Step 7: Syncing This Repository & Start Page

Clone this repository onto the tablet at `/home/tablet/browserTablet`:
```bash
cd ~
git clone https://github.com/guidooswald/browserTablet.git ~/browserTablet
```

Whenever you update links or tiles in Git, updating the tablet is simply:
```bash
cd ~/browserTablet && git pull
```
Then tap **↻ Reload** on the top bar.

---

## Step 8: Built-in Speakers (`wm5102` + `gpio-crystalcove`) on Debian 13

Debian 13's stock `6.12` kernel omits the **Wolfson WM5102** (`CONFIG_MFD_ARIZONA_SPI`, `CONFIG_MFD_WM5102`, `CONFIG_SND_SOC_WM5102`, `CONFIG_SND_SOC_INTEL_BYTCR_WM5102_MACH`) and **Crystal Cove PMIC GPIO** (`CONFIG_GPIO_CRYSTAL_COVE` for `INT33FD:00`), leaving PipeWire on `Dummy Output` (`Schein-Ausgabe`).  
*(Note: Do **not** switch to Liquorix `7.3.8`—its `arizona_spi`/`arizona_ldo1` probe deadlocks on Bay Trail with a `udev-worker` soft lockup.)*

Instead, build the 9 missing `.ko` modules against your exact running `linux-headers-$(uname -r)` + `linux-source-6.12` (either on a fast x86_64 PC/WSL2 chroot or directly on the tablet) and install them under `updates/`:

1. **Modules to compile from Debian `linux-source-6.12`:**
   - `drivers/gpio/gpio-crystalcove.ko` and `drivers/gpio/gpio-arizona.ko`
   - `drivers/mfd/arizona.ko` (compiled with `-DCONFIG_MFD_WM5102=1` including `arizona-core.o`, `arizona-irq.o`, `wm5102-tables.o`) and `drivers/mfd/arizona-spi.ko`
   - `drivers/regulator/arizona-ldo1.ko` and `drivers/regulator/arizona-micsupp.ko`
   - `sound/soc/codecs/snd-soc-arizona.ko` and `sound/soc/codecs/snd-soc-wm5102.ko`
   - `sound/soc/intel/boards/snd-soc-sst-bytcr-wm5102.ko`

2. **Install & enforce safe load order** (loading `gpio-crystalcove` and `arizona-ldo1` before `arizona-spi` prevents probe deferral/deadlocks):
   ```bash
   sudo mkdir -p /lib/modules/$(uname -r)/updates/wm5102
   sudo cp ~/wm5102-modules/*.ko /lib/modules/$(uname -r)/updates/wm5102/
   sudo depmod -a

   sudo tee /etc/modprobe.d/wm5102.conf >/dev/null <<'EOF'
   softdep arizona_spi pre: gpio_crystalcove arizona arizona_ldo1 arizona_micsupp gpio_arizona snd_soc_arizona snd_soc_wm5102 snd_soc_sst_bytcr_wm5102
   EOF

   sudo tee /etc/modules-load.d/wm5102.conf >/dev/null <<'EOF'
   gpio-crystalcove
   arizona
   arizona-ldo1
   arizona-micsupp
   gpio-arizona
   snd-soc-arizona
   snd-soc-wm5102
   snd-soc-sst-bytcr-wm5102
   arizona-spi
   EOF

   sudo apt-mark hold linux-image-amd64
   ```
   After rebooting, `aplay -l` lists `bytcr-wm5102` and PipeWire defaults to `Internes Audio Speakers`.

---

## Step 9: Lenovo Yoga Tablet 2 1051F Troubleshooting

- **Tablet won't boot after Debian install:**
  Confirm `/boot/efi/EFI/BOOT/BOOTIA32.EFI` exists. If missing, boot Rescue Mode from USB and re-run:
  ```bash
  apt install -y grub-efi-ia32
  grub-install --target=i386-efi --removable --no-nvram
  update-grub
  ```
- **No sound from internal speakers (`bytcr-wm5102`):**
  1. Run `aplay -l` and check that `bytcr-wm5102` appears (not just `Dummy Output`).
  2. Check `/usr/share/alsa/ucm2/Intel/bytcr-wm5102/` exists (from `alsa-ucm-conf`) and inspect kernel logs with `dmesg | grep -iE 'wm5102|arizona|sst'`.
  3. Run `alsamixer`, press `F6` to select `bytcr-wm5102`, and unmute (`M`) / raise speaker/headphone channels.
  4. **Bluetooth audio fallback & missing `BCM4324B3.hcd` firmware:** If internal speakers still misbehave, Bluetooth headphones/speakers work via PipeWire. On the 1051F, the Broadcom **BCM4324B3** Bluetooth chip reports `failed to load brcm/BCM4324B3.hcd` in `dmesg` unless you install the patch file:
     ```bash
     sudo wget -O /usr/lib/firmware/brcm/BCM4324B3.hcd \
       https://github.com/Asus-T100/firmware/raw/master/brcm/BCM4324B3.hcd
     sudo reboot
     ```
- **Screen or touchscreen is rotated wrongly:**
  1. Check the output name and transform via `wlr-randr` and update `~/.config/labwc/autostart` with `--transform 90`, `180`, `270`, or `normal`.
  2. If the touch matrix doesn't follow the display rotation automatically, bind the touch device to the output in `~/.config/labwc/rc.xml` inside `<touch deviceName="..." mapToOutput="DSI-1" />`.
- **Stuttering video or high CPU usage:**
  1. Run `LIBVA_DRIVER_NAME=i965 vainfo` to confirm `H264` `VAEntrypointVLD` is active.
  2. In Firefox check `about:support` (*Compositing* = `WebRender`, *Hardware Video Decoding*); in Chrome check `chrome://gpu`.
  3. Confirm **enhanced-h264ify** is blocking **VP9** and **AV1** (the Z3745 cannot decode VP9/AV1 in hardware).
- **Widevine DRM error on Sunrise TV / Zattoo / Prime Video:**
  - In Firefox, confirm *Play DRM-controlled content* is enabled and check `about:addons → Plugins` to verify Widevine CDM finished downloading.
  - Note that Linux browsers only provide **Widevine L3** (Prime Video caps at SD/720p).
  - If Sunrise TV or Zattoo rejects Firefox on Linux, switch `autostart` to **`google-chrome-stable`** (Option B). If a portal still rejects Linux solely by User-Agent string, test a Chrome-on-Windows user-agent extension.
- **Random freezes when idle or resuming from sleep:**
  Add `intel_idle.max_cstate=1` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`, run `sudo update-grub`, and reboot.
