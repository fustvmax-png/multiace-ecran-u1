<p align="center">
  <img src="docs/hero-multiace-ecran-u1.png" alt="MultiACE on the Snapmaker U1 screen" width="100%">
</p>

<h1 align="center">MultiACE on the Snapmaker U1 screen</h1>

<p align="center">
  <strong>Your ACE Pro units right on the printer's touchscreen,<br>
  while keeping the original Snapmaker screen.</strong>
</p>

<p align="center">
  <a href="README.md">Français</a> | <strong>English</strong>
</p>

<p align="center">
  <img alt="Version v1.43 Latest" src="https://img.shields.io/badge/version-v1.43%20Latest-10b981?style=for-the-badge">
  <img alt="1 to 4 ACE" src="https://img.shields.io/badge/ACE-1%20to%204-0f766e?style=for-the-badge">
  <img alt="9 languages" src="https://img.shields.io/badge/languages-9-334155?style=for-the-badge">
  <img alt="Unofficial project" src="https://img.shields.io/badge/project-unofficial-f59e0b?style=for-the-badge">
</p>

> [!IMPORTANT]
> **Unofficial, independent project**, not affiliated with Snapmaker.
> **It does not modify the firmware.** The original Snapmaker screen and
> its settings are untouched: only the **MultiACE** button is added.
> **Reliability first.**

---

## ⬇️ Download v1.43

| | File | Link |
|---|---|---|
| 🖥️ **Windows graphical installer** | `MultiACE-Installer.exe` | **[⬇ Download the installer](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.43/MultiACE-Installer.exe)** |


Current version: **v1.43 (Latest)** —
**New in v1.43:** **Normal / Development** choice in **More → Update** — Normal (default) is the tested version, Development is untested and for trying out only; stopping Development returns to the normal version. [see the Release](https://github.com/fustvmax-png/multiace-ecran-u1/releases/tag/v1.43).
**Older versions are kept** in the
[Releases](https://github.com/fustvmax-png/multiace-ecran-u1/releases).

### 🎬 Videos

- ▶️ **[Full video](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.43/MultiACE-ecran-U1-video-complete-v1.26.mp4)** — complete installation and use
- ▶️ **[Short demo](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.43/MultiACE-ecran-U1-demo.mp4)**

---

## ✨ What the app does

MultiACE opens **on top of** the original screen while you manage your
ACE units, then **Back** returns you to the Snapmaker screen, just like
before. Nothing is replaced.

| | Feature |
|---|---|
| 🖨️ **1 to 4 ACE, automatic** | 1 ACE = ACE 1 only, 2 ACE = ACE 1 and ACE 2, and so on up to 4. Simple menu: **ACE / Files / More**. |
| 🎨 **Photo of the real ACE Pro** | Spools in their real colours, readable labels (e.g. **T1 PLA**, percentage), green frame = loaded spool. Tap a spool: **Load / Unload / Edit** colour, material, quantity. |
| 🔀 **Automatic ACE switching** | Loading a spool from **the other ACE** onto an already loaded head **unloads the old one first**, then loads the new one, automatically. |
| 🧵 **Snapmaker heads under the ACE** | T1 to T4 in reduced size, with their link: **ACE/slot**, **free ACE** or **Original** (original feeder, Head mode). |
| 🔥 **Drying** | Start / stop drying on each ACE, **even while printing**. |
| 📂 **Files: All / Queue** | Your G-code files and the print queue, with a **full preflight** before starting. |
| ✅ **Preflight + options** | Pick the spool for each colour, swap plans, and **Timelapse / Levelling / Dynamic flow** options (remembered, off by default). |
| ↩️ **Automatic return to the original screen** | After a successful immediate start, MultiACE **closes by itself** and the original screen shows the print, with **Pause / Cancel** as before. Queue only: MultiACE stays open. |
| 🎨 **Appearance of your choice** | **More → Appearance**: ACE Photo (default), Big spools, Slot cards or Clear list; colour **Emerald green** (default), Blue, Orange or Purple, harmonised across all menus. Choice remembered. |
| 🗂️ **More → Spools and Config** | Spool stock by colour, and simple MultiACE settings, right on the screen. |
| 🌍 **9 languages** | French, English, German, Spanish, Italian, Portuguese, Turkish, Russian, Dutch. Automatic from the printer, or **More → Language** (choice remembered). |
| 🔔 **Update from the screen** | Automatic **“Update available”** banner on the ACE screen, then update in one tap, no PC needed. |

<p align="center">
  <img src="docs/apercu-ecrans-multiace.png" alt="MultiACE screens: ACE 1 photo, spool panel, drying, ACE 2" width="100%">
</p>

---

## 🛠️ Installation (first time, from Windows)

### Before installing: enable SSH access in paxx12

1. On the printer screen: **Settings → Maintenance → Advanced mode**,
   enable it, then **restart** the printer.
2. On the computer, open `http://PRINTER-IP/firmware-config/`
3. Scroll down to **SSH Access** and set it to **Enabled**.
4. Restart the printer if it asks.

> [!WARNING]
> **Do not connect the printer to a Wi-Fi repeater, especially a
> TP-Link Deco.** The Deco can give it an IP address ending in **100**
> and make you lose access to Fluidd and your slicers.
> Connect the printer directly to your router's Wi-Fi.

## Easy install (Windows) — graphical installer

<p align="center"><img src="docs/MultiACE-Installer-graphique-apercu.png" alt="MultiACE graphical installer" width="720"></p>



Download **[MultiACE-Installer.exe](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.43/MultiACE-Installer.exe)** (direct link), double-click, type the printer IP address and the SSH password, click **Install**. Not while printing, paxx12 SSH enabled first. Normal version v1.43 installed over the previous one.

Unsigned program: Windows SmartScreen may warn, More info then Run anyway only if the file really comes from here. Fingerprint in SHA256SUMS.

**Uninstall** removes only our program. Debug mode, yellow IP, and decay71's multiACE are kept. Does not modify the firmware, the original screen or its settings.

### Install (ZIP method, advanced)

1. Download the ZIP from the v1.43 release files and **extract the whole ZIP** into a new folder.
2. Double-click **`1-Install.bat`**, type the **printer IP**, confirm
   with **`y`**, type the SSH password if asked.
   > 💡 While typing the password, **nothing is displayed: that is
   > normal**. Type it and press Enter.
3. Double-click **`4-Enable-MultiACE-button.bat`**, same IP, **`y`**.
4. On the printer home screen, **long-press** the green **MultiACE**
   button to open. **Back** = original Snapmaker screen.

Installs **over the old version**: nothing to uninstall first.
The `paquet-multiace.dat` file is the program: do not open it,
`1-Install.bat` sends it by itself.

### The other launchers

| Launcher | What it does |
|---|---|
| `2-Read-only-test-30-seconds.bat` | Read-only test, 30 seconds, no commands |
| `3-Open-MultiACE.bat` | Open MultiACE from the computer |
| `5-Disable-MultiACE-button.bat` | Remove the MultiACE button from the screen |
| `6-Uninstall.bat` | Uninstall completely |

> **Changed SSH key** (`REMOTE HOST IDENTIFICATION HAS CHANGED`): the
> printer key is remembered in the installer folder, not in Windows.
> If it changed (firmware reinstalled, IP reused), the launcher explains,
> asks for confirmation, forgets the old key for that address and retries
> once. Only confirm if it really is your printer, on your network.

---

## 🔄 Updating (afterwards, from the screen)

After the first installation, no PC needed:

- If a newer version exists, an **“Update available — Tap to update”**
  banner appears automatically on the ACE screen.
- Or manually: **More → Update → Check**, then **Update**
  (tap confirmation, not while printing).
- Progress is shown, then **“Update done”**: MultiACE closes and the
  MultiACE button comes back, without restarting the printer.
  If needed: **More → Reactivate MultiACE**.

---

## ⚠️ Good to know

### Yellow IP address on the screen: that is normal

It comes from the **paxx12 debug/persistence mode**, needed for MultiACE
to come back after a printer restart. **Do not disable this mode**:
without it, the MultiACE button can disappear on restart, and decay71's
multiACE project can be affected too. **Debug mode changes nothing about
printing.** Hiding this IP address would require an integration in the
**paxx12 firmware itself**.

### Independent from decay71's multiACE project

This project **is not part of decay71's multiACE project**: it is an
independent touchscreen interface that uses it. **A huge thank you to
decay71** for his multiACE project, its installation and his enormous
work. 🙏

### Reliability

- **It does not modify the firmware.**
- The original Snapmaker screen and its settings are untouched:
  only the **MultiACE** button/logo is added, as before.
- The MultiACE web page (via the IP) is not modified: the app reads the
  info and only sends the actions you tap.
- Tap confirmations before commands, blocked while printing (except
  drying), return to the original screen always possible with **Back**.

Unofficial community project, provided as is with no warranty, not
affiliated with Snapmaker. Test carefully, on a small part first.

---

<p align="center">
  <strong>App made by fustvmax-png</strong><br>
  MultiACE U1 screen <strong>v1.43</strong> · Unofficial project, not affiliated with Snapmaker
</p>
