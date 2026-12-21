# MultiACE Screen for Snapmaker U1

[Français](README.md) | **English**

> **Unofficial project**, not affiliated with Snapmaker.<br><br>⚠️ **After updating from the screen, the screen stays open and the MultiACE button comes back after Back, without restarting the printer.** ✅ Update tested OK by Fabrice.

> [!WARNING]
> **Warning: community software provided as-is, without warranty. It modifies the printer screen display. Restoring the original is possible at any time with the included restore tool.** **It does not modify the firmware.**

MultiACE Screen for Snapmaker U1 lets you choose which ACE to show on the screen. In **v1.31**, the loaded spool shows its **type**, **color**, **brand** and **slot**.

![MultiACE Screen for Snapmaker U1 — demo](docs/MultiACE-ecran-U1-v1.26-apercu.png)

**Full v1.26 demo video:**

[Full v1.26 video](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.31/MultiACE-ecran-U1-video-complete-v1.26.mp4)

## What's new in v1.31: screen stays open after updating, button back without restarting

- **Screen stays open after updating**: after updating from the screen, the screen stays open.
- **Button comes back after Back**: the MultiACE button comes back after **Back**, without restarting the printer.
- **Improved language detection**: the screen language is detected more reliably.
- **English by default**: if the language is not detected, the display falls back to English.
- **Remembered language choice**: in **Plus → Language**, your language choice is remembered.
- **Reactivate without restarting**: after updating from the screen, MultiACE can be reactivated without restarting the printer.
- **Complete English installer**: the English installer is now complete (see the EN ZIP in the Releases).
- **Changed SSH key handled**: the installer handles the case where the printer's SSH key has changed.
- **Enable SSH first**: enable SSH in the **paxx12** firmware before starting the installation.
- **Invisible password: that's normal**: when you type the SSH password, nothing is shown on screen, that's normal, keep typing and confirm.
- **Drying while printing**: drying can continue while printing.
- **Small MultiACE button on the print page**: a small MultiACE button was added on the print page.
- **Languages**: interface in several languages: **Preflight**: check before printing: **File**: print queue: **Plus**: Plus features: **Spools**: spool management: **Config**: configuration: **filament grid**: filaments in a grid: **mounted photos**.
- **MultiACE button** on the first home screen, aligned with the other buttons.
- **"Green frame"** on the active ACE (printing or drying).
- **Works with a single ACE**: display and drying adapted.
- **Drying information**: duration and temperature before and during drying.
- **Drying and printing in parallel**: dry on the free ACE units while printing, and switch whenever you want.
- **Nozzle and bed control** during drying, and a **"Stop drying"** button.
- **No automatic updates**: no risk of losing the MultiACE display at the next Snapmaker update.

## Requirements

- **Snapmaker U1** printer with one or more **ACE** modules.
- **Windows** computer.
- Computer and printer on the **same local network**.
- **SSH enabled in the paxx12 firmware before installing.**

## Installation

1. Enable **SSH** in the printer's **paxx12** firmware, before starting the installation.
2. Download and unzip **MultiACE-screen-U1-Windows-v1.31-EN.zip** from the [Releases](../../releases).
3. Run **1-Installer-MultiACE.bat**.
4. Enter your U1's **IP address**.
5. If an SSH password is requested, type it: **nothing is shown while typing, that's normal**. If the printer's SSH key has changed, the installer handles that case.
6. Installation runs **automatically** on the printer, then the screen restarts.
7. **Confirm** in the application window: the MultiACE display is in place.

## Updating and restoring the original

- To update, simply run **1-Installer-MultiACE.bat** again with the new version.
- After updating from the screen, the screen stays open: press **Back**, the MultiACE button comes back **without restarting the printer**.
- To change the language, go to **Plus → Language**: your choice is remembered.
- To return to the original display, run **2-Restaurer-origine.bat**.

## Disclaimer

Community software provided **as-is, without warranty**. It modifies the printer screen display. Restoring the original is possible at any time with the included restore tool.
