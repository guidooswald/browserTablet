# browserTablet

Turn a **Lenovo Yoga Tablet 2 1051F** into a fast, touch-only fullscreen browser and streaming appliance—with no mouse or physical keyboard needed after initial setup.

## Goal

Boot directly into a distraction-free browser with an oversized touch control bar, on-screen keyboard toggle, and a large-button local start page giving one-tap access to streaming services such as:

- Sunrise TV
- Zattoo
- Prime Video
- Amazon Music
- ARD Mediathek
- ZDF Mediathek
- Play SRF

## Target Hardware

- **Device:** Lenovo Yoga Tablet 2 1051F
- **CPU:** Intel Atom Z3745 (Bay Trail-T, 64-bit capable)
- **Firmware:** 32-bit UEFI (`IA32` — requires `bootia32.efi` / `grub-efi-ia32`)
- **Memory & Storage:** 2 GB soldered LPDDR3 RAM, 32 GB eMMC
- **Display:** 10.1" IPS 1920×1200

## Software Stack

- **OS:** Debian 13 (Trixie) minimal `amd64` (64-bit is required for Widevine DRM) + `zram` compressed swap (`systemd-zram-generator`)
- **Wayland Compositor:** `labwc` (1.5× display scaling, borderless maximized browser, `tty1` auto-login)
- **Touch Bar & Virtual Keyboard:** `waybar` (oversized 52 px top touch buttons for Home, Back, Reload, Keyboard, Volume, Brightness, Wi-Fi, Battery, Sleep) + `wvkbd`
- **Browser & Video Decode:** Firefox ESR (or Google Chrome fallback) with Widevine DRM enabled, `enhanced-h264ify`, and Intel Gen 7 hardware H.264 decoding via `i965-va-driver` (`LIBVA_DRIVER_NAME=i965`)

## Repository Layout & Roadmap

- [SETUP.md](SETUP.md) — Step-by-step installation, 32-bit UEFI USB creation, system tuning, Wayland/browser configuration, auto-boot, and 1051F troubleshooting guide.
- `startpage/` *(coming next)* — Local HTML start page with large, touch-friendly media tiles.

## Syncing on the Tablet

Clone this repository on the tablet as user `tablet`:

```bash
git clone https://github.com/guidooswald/browserTablet.git ~/browserTablet
```

To pull future updates (such as the HTML start page):

```bash
cd ~/browserTablet && git pull
```
