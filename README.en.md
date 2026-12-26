<p align="center">
  <img src="docs/MultiACE-screen-U1-README-hero-v2.0.4.png" alt="MultiACE on the Snapmaker U1 screen" width="100%">
</p>

<h1 align="center">MultiACE on the Snapmaker U1 screen</h1>

<p align="center">
  <strong>Your ACE Pro units right on the printer's touchscreen,<br>
  while keeping the original Snapmaker screen.</strong>
</p>

<p align="center">
  <a href="README.md">French</a> | <strong>English</strong>
</p>

<p align="center">
  <img alt="Version v2.0.5 Latest" src="https://img.shields.io/badge/version-v2.0.5%20Latest-10b981?style=for-the-badge">
  <img alt="1 to 4 ACE" src="https://img.shields.io/badge/ACE-1%20to%204-0f766e?style=for-the-badge">
  <img alt="9 languages" src="https://img.shields.io/badge/languages-9-334155?style=for-the-badge">
  <img alt="Unofficial project" src="https://img.shields.io/badge/project-unofficial-f59e0b?style=for-the-badge">
</p>

> [!IMPORTANT]
> **New version v2.0.5 — Latest.** This is the normal version to install: print history with relaunch, preflight with file photo and colour comparison, adjustable purge, end-of-print notification, thumbnails in the file colours, remaining time and finish time, maintenance and print cost, a simple return to the original screen, and a reliability audit, and a fix for the running-command message translations in all 9 languages (issue #2). The previous **v2.0.4, v2.0.3, v2.0.2 and v1.43 versions are kept** in the [releases](https://github.com/fustvmax-png/multiace-ecran-u1/releases).
>
> MultiACE sits alongside the original Snapmaker screen: **it does not modify the firmware, the original screen or your settings.** A button takes you back to the Snapmaker screen at any time.

## 🎬 Detailed video in English

Watch it directly below, no download needed:

https://github.com/user-attachments/assets/71140c8a-5bda-4884-a7a2-939f274a1348

**Video preview:**

![Video preview](https://github.com/user-attachments/assets/aab6e9a2-0410-48e7-9ffb-9b98f52d2d9c)


## ✨ v2.0.5 interface

Home screen with a photo of the ACE units and spools in their real colours, 9 theme colours, 9 languages, print history with relaunch, preflight with the file photo, colour comparison and a thumbnail repainted in the chosen spool colours, adjustable purge, end-of-print notification, thumbnails in the file colours, remaining time and finish time, head maintenance, print cost, adjustable flow during printing with no “blocked” message, and a simple, direct return to the original screen.

## 📥 Download

### Windows installer

<table>
<tr>
<td width="55%" valign="top">

![MultiACE Windows installer](docs/MultiACE-Installer-EN-v204.png)

</td>
<td valign="top">

**[⬇️ Download the Windows installer (.exe) — direct link](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v2.0.5/MultiACE-Installer.exe)**

Windows installer v2.0.5. Double-click the downloaded file, enter the printer's IP address in the installer (it does not detect the printer automatically), then follow the wizard: it installs the Normal channel over the existing installation, without redoing everything.

</td>
</tr>
</table>

### Normal version v2.0.5 (Latest) — ZIP

- **[MultiACE-screen-U1-Windows-v2.0.5-EN.zip](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v2.0.5/MultiACE-screen-U1-Windows-v2.0.5-EN.zip)** — English version
- **[MultiACE-ecran-U1-Windows-v2.0.5.zip](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v2.0.5/MultiACE-ecran-U1-Windows-v2.0.5.zip)** — French version

Previous versions kept: **[v2.0.3](https://github.com/fustvmax-png/multiace-ecran-u1/releases/tag/v2.0.3)**, **v2.0.2** and **[v1.43](https://github.com/fustvmax-png/multiace-ecran-u1/releases/tag/v1.43)**.

## What MultiACE does

Control up to **4 ACE Pro units (16 spools)** from the Snapmaker U1 touchscreen: spool and printer status, filament loading and unloading, drying, printing from the printer's files or a USB stick, pause and resume, live camera, Klipper console, maintenance and statistics. Interface available in **9 languages**.

## Installation

1. Download the Windows installer above (or the v2.0.5 ZIP) and run it from a PC on the same network as the printer.
2. Enter the printer's IP address in the installer (no automatic detection).
3. Follow the wizard to the end, then restart the printer if asked.
4. On the printer screen, tap the **MultiACE** button to open the new interface; the back button returns to the original Snapmaker screen.

## Updates

- **Normal**: version **v2.0.5 (Latest)**, the normal version recommended for everyone.
- **Development**: test channel, for trials only; install it only if you are asked to.
- **Previous v2.0.3, v2.0.2 and v1.43 versions**: kept in the releases if you need to go back.

## 🟡 Debug: the IP address in yellow

If the IP address is shown **in yellow** on the debug screen, the printer is reachable but a check needs your attention: note the IP address shown in yellow, make sure the PC and the printer are on the same network, then try again entering that IP address in the installer. If it stays yellow, include the yellow IP address and a photo of the debug screen in your help request.

## Uninstall

The Windows installer offers uninstall, which removes MultiACE and restores the original Snapmaker screen. Your original settings are not modified.

## Independent project

An **independent, unofficial project**, not affiliated with Snapmaker or Anycubic. Many thanks to **decay71** for their great MultiACE project. This project is completely independent: it has nothing to do with **decay71**'s project and is not part of their project.

## Help

A question or a problem? Open an [issue](https://github.com/fustvmax-png/multiace-ecran-u1/issues) with your version (v2.0.5), the number of ACE units and, for debug issues, the IP address shown in yellow.

---

<p align="center">MultiACE U1 screen — v2.0.5 (Latest) · Previous v2.0.3, v2.0.2 and v1.43 versions kept</p>

## Important warnings

- **paxx12 firmware SSH: enable it before** running the MultiACE installer (before any install or update).
- **Install while not printing**: never run the installation while a print is in progress.
- **Yellow IP / debug mode: it is required, keep it.** The IP address shown in yellow and debug mode are required for MultiACE to work; leave them enabled. This **does not change anything about printing**.
- **No Deco Wi-Fi repeater**: do not use a Wi-Fi repeater (such as Deco) between the printer and the network; connect the printer directly to the main Wi-Fi.
- **SmartScreen**: the installer is **not signed**, so Windows SmartScreen may show a warning; this is normal for an unsigned executable.
- MultiACE **does not modify the firmware, the original screen, or your settings**.
- Many thanks to **decay71** for their great MultiACE project. This project is completely independent: it has nothing to do with **decay71**'s project and is not part of their project.
