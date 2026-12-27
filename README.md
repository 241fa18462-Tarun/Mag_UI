git clone https://github.com "$env:TEMP\Mag_UI_update"
cd "$env:TEMP\Mag_UI_update"

@'
# Mag_UI

A collection of Windows desktop customization themes and environments (**FluidWin**, **WacOS**, **AutumnDeck**, **PixelPerch**, **BubuOS**, and **Drapeo**).

## 📥 Downloads
- **[Open Releases Download Page (v1.0.0)](https://github.com)**
- **[Direct Download: FluidWin-1.4.0.zip](https://github.com)**
- **[Direct Download: WacOS-2026-11-29.zip](https://github.com)**
- **[Direct Download: AutumnDeck-Setup-2.2.2.exe](https://github.com)**
- **[Direct Download: PixelPerch-Setup.exe](https://github.com)**
- **[Direct Download: BubuOS-Setup.exe](https://github.com)**
- **[Direct Download: DrapeoSetup.exe](https://github.com)**

---

## 🪟 FluidWin — Setup & Step-by-Step Guide
- **🎥 Video Tutorial:** [Watch FluidWin Setup Guide on YouTube](https://youtu.be)

### Step-by-Step Rules:
1. **System Requirement:** Make sure you are running **Windows 11**.
2. **Download & Extract:** Download **FluidWin-1.4.0.zip** from the link above and extract the folder.
3. **Launch FluidWin:** Run the FluidWin executable inside the extracted folder (it runs safely on top of Windows without modifying system files).
4. **Customize & Exit:** Enjoy the glass dock, interactive notch, and smooth window animations; close the app anytime to return Windows to its normal state.

---

## 🍏 WacOS — Setup & Step-by-Step Guide
- **🎥 Video Tutorial:** [Watch WacOS Setup Guide on YouTube](https://youtu.be)

### Step-by-Step Rules:
1. **Download & Extract:** Download **WacOS-2026-11-29.zip** from the link above and extract all files to a folder.
2. **Install / Run:** Follow the video guide above and run the setup/launcher script inside the extracted folder.
3. **Safe Overlay Mode:** WacOS runs on top of your existing Windows desktop without deleting your files.
4. **Emergency Exit Shortcut:** Press **Ctrl + Shift + Alt + F12** at any time to close WacOS and return straight to Windows Explorer.

---

## 🍂 AutumnDeck — Setup & Step-by-Step Guide
- **🎥 Video Tutorial:** [Watch AutumnDeck Setup Guide on YouTube](https://youtu.be)

### Step-by-Step Rules:
1. **Create a Restore Point:** Before applying major shell, taskbar, or live wallpaper changes, create a **Windows System Restore Point**.
2. **Download & Install:** Download **AutumnDeck-Setup-2.2.2.exe** from the link above and run the standard Windows installer setup.
3. **Customize Your Desktop:** Launch AutumnDeck to apply taskbar themes, top-bar docks, custom clock/visualizer widgets, and preset suites.
4. **Performance Tip:** If you are on a low-end PC, disable heavy mouse-reactive or audio-reactive live wallpapers to keep Windows smooth.

---

## 🏝️ PixelPerch — Setup & Step-by-Step Guide
- **🎥 Video Tutorial:** [Watch PixelPerch Setup Guide on YouTube](https://youtu.be)

### Step-by-Step Rules:
1. **System Requirement:** Make sure you are running **Windows 11**.
2. **Download & Install:** Download **PixelPerch-Setup.exe** from the link above and run the installer (if Windows SmartScreen appears, click **More info** → **Run anyway**).
3. **Enable the Glass Dock:** Right-click the PixelPerch tray icon near the clock, open **Settings**, and toggle on the **Glass Dock** under Taskbar settings.
4. **Quick Shortcuts & Restore:** Press **Alt + Space** to open quick search, or right-click the dock/tray icon anytime to restore the standard Windows taskbar.

---

## 🖥️ BubuOS — Setup & Step-by-Step Guide

### Step-by-Step Rules:
1. **Create a Restore Point:** Before applying a full desktop shell or macOS-style environment, create a **Windows System Restore Point**.
2. **Download & Install:** Download **BubuOS-Setup.exe** from the link above and run the installer (if Windows SmartScreen appears, click **More info** → **Run anyway**).
3. **Customize Your Desktop:** Launch **BubuOS** to enable the top menu bar, bottom glass app dock, desktop clock/calendar/weather widgets, and slide-out Control Center.
4. **Exit & Restore:** Close or exit BubuOS from the top menu bar or system tray to return straight to your standard Windows desktop.
<img width="1920" height="1080" alt="screenshot" src="https://github.com/user-attachments/assets/d80ce6ab-b594-48ef-825c-3becb89ad158" />

---

## 🎨 Drapeo — Setup & Step-by-Step Guide
- **🌐 Official Website:** [Drapeo Official Site](https://drapeo.kaizky.workers.dev/)

### Step-by-Step Rules:
1. **System Requirement:** Supports **Windows 10 & Windows 11**.
2. **Download & Install:** Download **DrapeoSetup.exe** from the link above and run the installer (if Windows SmartScreen appears, click **More info** → **Run anyway**).
3. **Pick One of 7 Looks:** Open **Settings (`Win + ,`)** to choose between **Material**, **Arcade**, **Windows 11**, **Neo**, **Nothing**, **Matte**, and **Liquid Glass**, and toggle parts like the **Top Bar**, **Dynamic Island**, **Full-Screen Kinetic Lyrics**, **Dock**, and **Start Menu**.
4. **Useful Shortcuts & Restore:** Use **`Win + A`** (Dashboard), **`Win + C`** (Clock & Calendar), **`Win + T`** (Tasks & Focus Timer), **`Win + V`** (Clipboard), and **`Win + W`** (Wallpaper Picker); uninstall or exit anytime to restore the normal Windows taskbar.
'@ | Set-Content -Path README.md -Encoding UTF8

git add README.md
git commit -m "Add BubuOS and DrapeoSetup.exe with official site and setup guide"
git push origin main
cd $HOME
Remove-Item -Recurse -Force "$env:TEMP\Mag_UI_update"
<img width="1920" height="1080" alt="screenshot" src="https://github.com/user-attachments/assets/1c5ba6f5-ca69-43a9-ac0b-ea6f4059559c" />
