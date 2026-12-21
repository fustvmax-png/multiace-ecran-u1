# MultiACE Screen for Snapmaker U1

[Français](README.md) | **English**

> **Unofficial project**, not affiliated with Snapmaker.<br><br>⚠️ **After updating from the screen, restart the printer to reactivate MultiACE.** ✅ Update tested OK by Fabrice.

> [!WARNING]
> **Warning: community software provided as-is, without warranty. It modifies the printer screen display. Restoring the original is possible at any time with the included restore tool.** **It does not modify the firmware.**

MultiACE Screen for Snapmaker U1 lets you choose which ACE to show on the screen. In **v1.28**, the loaded spool shows its **type**, **color**, **brand** and **slot**.

![MultiACE Screen for Snapmaker U1 — demo](docs/MultiACE-ecran-U1-v1.26-apercu.png)

**Full v1.26 demo video:**

[Full v1.26 video](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.28/MultiACE-ecran-U1-video-complete-v1.26.mp4)

## What's new in v1.28: drying while printing, small MultiACE key on the print page, screen update

- **Drying while printing**: drying can continue during a print.
- **small MultiACE key on the print page**: added a small MultiACE key on the print page.
- **Languages**: interface in several languages; **preflight**: check before printing; **queue**: print queue; **Plus**: Plus features; **Spools**: spool management; **Config**: settings; **filament grid**: filaments shown as a grid; **mounted photos**.
- **MultiACE key** on the first home screen, aligned with the other keys.
- **Green frame** around the active ACE (printing or drying).
- **Works with just 1 ACE**: display and drying adapted accordingly.
- **Drying info**: duration and temperature before and during drying.
- **Drying and printing in parallel**: dry on the free ACE units during a print, and swap whenever you like.
- **Nozzle and bed control** during drying, and a **"Stop drying"** button.
- **No automatic updates**: no risk of losing the MultiACE display at the next Snapmaker update.

## Requirements

- **Snapmaker U1** printer with one or more **ACE** modules.
- **Windows** computer.
- Computer and printer on the **same local network**.

## Installation

1. Download and unzip **MultiACE-ecran-U1-Windows-v1.28.zip** from the [Releases](../../releases) page.
2. Run **1-Installer-MultiACE.bat**.
3. Enter **your U1's IP address**.
4. Installation happens **automatically** on the printer, then the screen restarts.
5. **Confirm** in the app window: the MultiACE display is in place.

## Updating and restoring the original display

- To update, simply run **1-Installer-MultiACE.bat** again with the new version.
- To return to the original display, run **2-Restaurer-origine.bat**.

## Disclaimer

Community software provided **as is, without warranty**. It modifies the printer's screen display. Restoring the original display is possible at any time with the included restore tool.
