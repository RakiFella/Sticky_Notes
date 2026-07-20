# LinSticky

Modern sticky notes application built with Python, GTK4, and Libadwaita for Linux.

### **Version**: 2.0.3
_______________

> [!IMPORTANT]
> **This is the new GTK4/Libadwaita version.**  
>  
> ⚠️ **Backward compatibility notice:**  
> This version is **NOT compatible with stickers created in previous versions** (PyQt6 v1.x).  
> Existing stickers **will not be migrated automatically**, so please **save or export any important text in advance** before installing this version.  
>  
> If you are looking for a **legacy version**, please use the original **PyQt6 version (v1.4.1)** available in the  
> 👉 [legacy branch](https://github.com/pavel-glukhov/linsticky/tree/legacy).

_______________

![example of app](pic/example_2.0.0.png)

## 📑 Table of Contents
- [Features](#-features)
- [About This Fork](#about-this-fork)
- [Installation](#installation)
  - [Build the DEB Package (Recommended)](#build-the-deb-package-recommended)
  - [Build the Snap Package](#build-the-snap-package)
- [Troubleshooting Localization](#troubleshooting-localization)
- [Credits](#credits)


## About This Fork

This repository is an independently maintained copy of [LinSticky](https://github.com/pavel-glukhov/linsticky) by Pavel Glukhov, based on v2.0.3. It is not affiliated with or officially connected to the original project.

**Change made in this copy:** the unused `network` plug was removed from `snap/snapcraft.yaml`, since the application makes no network calls of any kind — it's a fully offline, local-only app. This has no effect on functionality; it simply removes a permission the app never used.

> [!NOTE]
> The instructions below build packages **from this repository's own source code**. They do not download anything from the original author's Snap Store listing or GitHub releases.

## ✨ Features

- 📝 Smart Sticky Notes
Create, edit, and organize your notes in a clean, distraction-free interface designed for daily use.
- 🎨 Custom Color Palette
Personalize your notes by choosing colors that match your workflow and mood.
- ✍️ Rich Text Preservation
All text formatting is reliably saved, so your notes always look exactly as intended.
- 🌍 Multilingual Support
Use the app in multiple languages, including:
  - English
  - Русский
  - Español
  - Deutsch
  - Français
  - 简体中文
  - Português (Brasil)
  - Türkçe
  - Қазақша
- 🖥️ Modern GNOME Experience
A refreshed interface that follows current GNOME / Adwaita design guidelines for a native look and feel.
- Support of dark theme.

## Installation

Both methods below build the package directly from the source code in this repository. Nothing is downloaded from the original author's Snap Store listing or GitHub releases.

### Build the DEB Package (Recommended)

The DEB package runs with normal filesystem access — no sandbox — which matters if you plan to store your notes database (`db_path` in Settings) on an external or removable drive.

```bash
# 1. Clone this repository
git clone https://github.com/RakiFella/Sticky_Notes.git
cd Sticky_Notes

# 2. Install build dependency
sudo apt update
sudo apt install -y jq dpkg-dev

# 3. Build the .deb from this repo's source
bash build_deb_package.sh

# 4. Install runtime dependencies
sudo apt install -y python3-gi gir1.2-gtk-4.0 gir1.2-adw-1 gir1.2-gtk-3.0 gir1.2-ayatanaappindicator3-0.1 gettext

# 5. Install the package that was just built
sudo dpkg -i io.linsticky.app_2.0.3_all.deb
sudo apt-get install -f   # installs any missing dependencies, if needed
```

### Build the Snap Package

The Snap version runs sandboxed (strict confinement). Its `home` plug does **not** grant access to external/removable drives mounted under `/media` or `/mnt` — use the DEB build above if you need to store notes outside your home folder.

```bash
git clone https://github.com/RakiFella/Sticky_Notes.git
cd Sticky_Notes

sudo snap install snapcraft --classic
snapcraft

sudo snap install ./linsticky_2.0.3_amd64.snap --dangerous
```

## Troubleshooting Localization

If the app's language doesn't change after selection:
1.  **Install Language Pack:**
    ```sh
    sudo apt install language-pack-[lang_code] 
    ```
2.  **Generate Locale:**
    ```sh
    sudo locale-gen [lang_code].UTF-8 
    ```
3.  **Restart:** Restart the application.

Check available locales: `locale -a`

## Credits

**Original project:**
- Author: Pavel Glukhov
- Repository: [github.com/pavel-glukhov/linsticky](https://github.com/pavel-glukhov/linsticky)
- Email: glukhov.p@gmail.com

**This copy:**
- Maintained independently at [github.com/RakiFella/Sticky_Notes](https://github.com/RakiFella/Sticky_Notes)

**License:** MIT License — see [LICENSE](LICENSE)
