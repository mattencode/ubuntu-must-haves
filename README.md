# Ubuntu Must-Haves

A script generator and a reference guide for fresh Ubuntu installations.

## Quick Start

1. Download [`ubuntu-install-script-generator.html`](ubuntu-install-script-generator.html) and open it in your browser.
2. Pick your apps, or click **Essentials** for the default set (Google Chrome, LibreOffice, VS Code, VLC, Remmina, Spotify).
3. Keep **Dry run** on first. Download the script, run it and check the output.
4. Turn **Dry run** off, download the script again and run it:

```bash
cd ~/Downloads
bash ubuntu-install.sh
```

Run the script as your normal user, not with `sudo`. The script asks for your password one time, at the start, and keeps the sudo session alive until it ends. Flatpak apps are installed system-wide with `sudo`, so no separate password window appears.

## What the generated script does

- Skips apps that are already installed. You can run the script again safely.
- Installs prerequisites (`curl`, `gpg`, `snapd`, `flatpak`, ...) in one run, only when they are missing.
- Adds all third-party sources first, then runs `apt-get update` one time and installs all APT and repository packages in **one** `apt-get install` run. If that run fails, it tries each app on its own, so one bad package does not stop the others.
- Uses the vendor's official key and a deb822 `.sources` file for each third-party repository (the old one-line `.list` format is deprecated in APT 3).
- Installs snaps and Flatpaks in batches.
- Shows a summary of installed, skipped and failed apps.

## Installation methods

| Badge | Meaning |
|-------|---------|
| apt | Package from the Ubuntu archive |
| snap | Snap Store package (Firefox and Thunderbird are snaps on Ubuntu; the apt packages only install the snap) |
| flatpak | Flathub package |
| repo | Vendor repository or vendor `.deb` (the page shows which) |

Google Chrome and Zoom come from the vendor's `.deb`. The Chrome package adds Google's own source (`/etc/apt/sources.list.d/google-chrome.sources`), so Chrome updates with your normal system updates.

## Files in this repository

- **ubuntu-install-script-generator.html** - The script generator (the single source for all install commands)
- **ubuntu-reference-guide.md** - Update alias, manual install commands and troubleshooting
- **README.md** - This file

## Requirements

- Ubuntu 22.04 LTS or newer (written for 24.04 and 26.04)
- Internet connection
- Sudo privileges

## Contributing

Feel free to suggest additional must-have applications or improvements!
