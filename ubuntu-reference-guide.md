# Ubuntu Reference Guide

## System Update Command

### Full System Update Command
```bash
sudo apt update && sudo apt full-upgrade -y && sudo snap refresh && { ! command -v flatpak >/dev/null || flatpak update -y; } && sudo apt autoremove -y && sudo apt autoclean
```

**What this does:**
- `apt update` - Refreshes package lists
- `apt full-upgrade` - Upgrades all packages (handles dependency changes better than `upgrade`)
- `snap refresh` - Updates Snap packages
- `flatpak update` - Updates Flatpak apps (only when Flatpak is installed)
- `apt autoremove` - Removes unused dependencies
- `apt autoclean` - Cleans up old package files to free disk space

---

## Creating a Bash Alias for System Updates

### Setup Instructions

1. **Open your `.bashrc` file:**
   ```bash
   nano ~/.bashrc
   ```

2. **Add these lines at the bottom:**
   ```bash
   # Custom alias to update all packages, snaps, flatpaks, and clean up the system
   # Usage: just type 'update-all' and press Enter
   alias update-all='sudo apt update && sudo apt full-upgrade -y && sudo snap refresh && { ! command -v flatpak >/dev/null || flatpak update -y; } && sudo apt autoremove -y && sudo apt autoclean'
   ```

3. **Save and exit:**
   - Press `Ctrl+X`
   - Press `Y`
   - Press `Enter`

4. **Reload your `.bashrc`:**
   ```bash
   source ~/.bashrc
   ```

### Using the Alias

Simply type:
```bash
update-all
```

The command will prompt you for your password when needed (because of the `sudo` commands inside the alias).

**Note:** You cannot run `sudo update-all` because aliases don't work with sudo. Just use `update-all` as-is.

---

## Installing Must-Have Applications

Use the script generator in this repository:

1. Download [`ubuntu-install-script-generator.html`](https://github.com/mattencode/ubuntu-must-haves/blob/main/ubuntu-install-script-generator.html) and open it in your browser.
2. Pick your apps (or click **Essentials**), keep **Dry run** on, download the script and run it to check what it will do.
3. Turn **Dry run** off, download the script again and run it:
   ```bash
   bash ~/Downloads/ubuntu-install.sh
   ```

> **⚠️ Security Warning:** Always review scripts before running them. Never blindly execute scripts from the internet without checking what they do first.

The generator is the single source for the install commands. The sections below are for manual installation.

---

## Installing Google Chrome

Google publishes an official `.deb` package (amd64 only). The package adds Google's own APT source (`/etc/apt/sources.list.d/google-chrome.sources`), so Chrome updates with your normal system updates.

```bash
sudo apt install -y ca-certificates curl
curl -fsSL -o /tmp/google-chrome-stable_current_amd64.deb https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y /tmp/google-chrome-stable_current_amd64.deb
rm -f /tmp/google-chrome-stable_current_amd64.deb
```

Verify the installation:
```bash
google-chrome --version
```

**Other channels:** after the stable install, the Google source also gives `google-chrome-beta`, `google-chrome-unstable` and `google-chrome-canary`:
```bash
sudo apt install google-chrome-beta
```

---

## Troubleshooting: Duplicate Repository Warnings

If you see warnings like:
```
Warning: Target Packages (main/binary-amd64/Packages) is configured multiple times...
```

two files describe the same repository. Find all of them:
```bash
grep -RIn --include='*.list' --include='*.sources' -- 'dl.google.com/linux/chrome' /etc/apt/
```

Keep only one file per repository. Common causes for Chrome:

- **An old `google-chrome.list` next to the new `google-chrome.sources`:**
  ```bash
  sudo rm -f /etc/apt/sources.list.d/google-chrome.list
  sudo apt update
  ```
- **Chrome was installed earlier with extrepo** (older versions of this guide). The extrepo file `extrepo_google_chrome.sources` and Google's `google-chrome.sources` then both exist. Disable the extrepo source and keep Google's:
  ```bash
  sudo extrepo disable google_chrome
  sudo apt update
  ```

---

## Individual Installation Instructions

### LibreOffice
LibreOffice usually comes pre-installed on Ubuntu. To install or update it:

```bash
sudo apt install libreoffice -y
```

### Visual Studio Code
**Method 1: Via Snap (easiest):**
```bash
sudo snap install code --classic
```

**Method 2: Via Microsoft's Repository** (as in the [official instructions](https://code.visualstudio.com/docs/setup/linux)):
```bash
# Import Microsoft GPG key
sudo apt install -y wget gpg
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | sudo gpg --dearmor --yes -o /usr/share/keyrings/microsoft.gpg

# Add VS Code repository (deb822 format)
printf '%s\n' 'Types: deb' 'URIs: https://packages.microsoft.com/repos/code' 'Suites: stable' 'Components: main' 'Architectures: amd64,arm64,armhf' 'Signed-By: /usr/share/keyrings/microsoft.gpg' | sudo tee /etc/apt/sources.list.d/vscode.sources > /dev/null

# Install VS Code
sudo apt update
sudo apt install code -y
```

If an old `/etc/apt/sources.list.d/vscode.list` exists, remove it to prevent duplicate warnings.

### VLC Media Player
```bash
sudo apt install vlc -y
```

### Remmina (Remote Desktop Client)
Remmina usually comes pre-installed on Ubuntu. To install or update it:

```bash
sudo apt install remmina -y
```

### Spotify
**Method 1: Via Snap (easiest):**
```bash
sudo snap install spotify
```

**Method 2: Via Spotify's Repository** (key from the [official instructions](https://www.spotify.com/download/linux/); the key changes from time to time, so check that page if `apt update` reports a missing key):
```bash
# Import Spotify GPG key into its own keyring
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.spotify.com/debian/pubkey_5384CE82BA52C83A.asc | sudo gpg --dearmor --yes -o /etc/apt/keyrings/spotify.gpg

# Add Spotify repository (deb822 format)
printf '%s\n' 'Types: deb' 'URIs: https://repository.spotify.com' 'Suites: stable' 'Components: non-free' 'Architectures: amd64' 'Signed-By: /etc/apt/keyrings/spotify.gpg' | sudo tee /etc/apt/sources.list.d/spotify.sources > /dev/null
sudo rm -f /etc/apt/sources.list.d/spotify.list

# Install Spotify
sudo apt update
sudo apt install spotify-client -y
```

If you used the old method, also remove the old key: `sudo rm -f /etc/apt/trusted.gpg.d/spotify.gpg`.

---

**Last Updated:** December 14, 2026
