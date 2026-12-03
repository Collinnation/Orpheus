# Orpheus

**Fix the tags, cover art, lyrics and file names of your ripped CDs and music library, in one click.**

Orpheus is a native app for Linux (GTK 4 and libadwaita, GNOME style) and for Windows (Windows 11 look) that finds your album on [MusicBrainz](https://musicbrainz.org),
shows you every change it is going to make, and only then writes clean tags, embeds the cover art and synced
lyrics, adds ReplayGain, renames the files and files the album in your music folder. FLAC and M4A. It can also
scan your whole library and line up what needs fixing.

Since 0.5.0 Orpheus is written in Rust: one native program on each system, no Python, no Qt. Your settings and your
saved library scans from 0.4.x carry over, and updates use the same signed feed as before.

![Orpheus welcome screen](screenshots/welcome.png)
![Review before anything is written](screenshots/review.png)
![Signed updates, checked against this page](screenshots/updates.png)

## Download

Go to the **[latest release](https://github.com/Collinnation/Orpheus/releases/latest)**.

| You use | Download | Then |
|---|---|---|
| **Linux, any distribution** (recommended) | `io.github.Collinnation.Orpheus.flatpakref` | Open it. GNOME Software shows an **Install** button. Everything Orpheus needs is included. Updates come through *Software* like any other app. |
| Linux, no internet during install | `Orpheus-<version>.flatpak` (one file) | Open it with *Software* or run `flatpak install Orpheus-*.flatpak`. It still needs the GNOME runtime (Flathub gives it automatically when online). |
| **Debian 13** (64-bit) | `orpheus_<version>_amd64.deb` | Open it with *Software*. It also adds the Orpheus update repository, so new versions arrive with your normal system updates. |
| **Arch Linux, CachyOS, Manjaro** | Use the Flatpak, or the Arch repository below | |
| **Windows 10 / 11** (64-bit) | `Orpheus-Setup-<version>-x64.exe` | Run it. Windows may say *"Windows protected your PC"*: click **More info → Run anyway** (see [Windows](#orpheus-for-windows) below). |

Not sure? Use the Flatpak (Linux) or the Windows installer.

<details><summary>Arch repository (signed)</summary>

```bash
curl -fsSL https://collinnation.github.io/Orpheus/orpheus.gpg | sudo pacman-key --add -
sudo pacman-key --lsign-key "$(curl -fsSL https://collinnation.github.io/Orpheus/FINGERPRINT)"
printf '\n[orpheus]\nServer = https://collinnation.github.io/Orpheus/arch/$arch\n' | sudo tee -a /etc/pacman.conf
sudo pacman -Syu orpheus
```

The repository holds Orpheus and a build of `rsgain` (ReplayGain). The signing key's fingerprint is in `FINGERPRINT`
at <https://collinnation.github.io/Orpheus/FINGERPRINT>; compare it with the one in the Release notes before trusting it.
</details>

<details><summary>Debian on the command line</summary>

```bash
sudo curl -fsSL https://collinnation.github.io/Orpheus/apt/orpheus-archive-keyring.gpg -o /usr/share/keyrings/orpheus-archive-keyring.gpg
printf 'Types: deb\nURIs: https://collinnation.github.io/Orpheus/apt\nSuites: stable\nComponents: main\nSigned-By: /usr/share/keyrings/orpheus-archive-keyring.gpg\n' | sudo tee /etc/apt/sources.list.d/orpheus.sources
sudo apt update && sudo apt install orpheus
```
</details>

**Minimum versions** (what was tested and what the dependencies need): Debian 13 "trixie", Arch (current), any
Flatpak-capable distribution; Windows 10 or newer. The Linux app needs libadwaita 1.7, which Debian 12 and Ubuntu 24.04
don't have: use the Flatpak there. The `.deb` and the Arch package are 64-bit (x86_64) builds.

## Orpheus for Windows

Orpheus fixes the tags, cover art, lyrics, ReplayGain and file names of your ripped albums (FLAC and M4A) using MusicBrainz, and files each album as `Artist\Album\01 Title.flac`. It needs Windows 10 or 11 (64-bit). It is the same Rust program as on Linux, with a native Windows 11 look (egui). Everything it needs is in the setup: no extra downloads.

### Install

1. Go to the **Releases** page and download **`Orpheus-Setup-<version>-x64.exe`**.
2. Double-click it. Windows will probably show a blue box, **"Windows protected your PC"**. That is normal: Orpheus is a small free project and the setup is not signed with a paid code-signing certificate, so Windows doesn't know it yet.
   - Click **More info**.
   - Click **Run anyway**.
3. In the setup, click **Next**, accept the licence, choose whether you want a desktop icon, click **Install**, then **Finish**. It installs just for you; it doesn't ask for an administrator password.
4. Open **Orpheus** from the Start menu.

If your antivirus complains, check that the file name and the size on the Releases page match what you downloaded, and see "Is it safe?" below.

### Use it

- **One album:** drag the album's folder from Explorer onto the Orpheus window (or click *Open Folder…*). Orpheus finds the release, shows you every change (old next to new) and waits. Click **Apply** and the album is tagged, given its cover and lyrics, and moved into your Music folder.
- **A whole library:** click *Scan Library…* and pick your music folder. Orpheus works through it in the background and tells you with a Windows notification when it's done; click the notification to go through the albums one at a time (**Apply & Next** or **Skip**).
- Your original files are never changed until the new ones are written and checked. If anything goes wrong, nothing is touched.

### Updates

*Settings (the ⋯ menu) → Preferences → Updates*: Orpheus can check for a new version when it starts (on by default), download it in the background (off by default), and install it when you click **Install and restart**. Turn *Check for updates* off and Orpheus never contacts the update server. Every update is signed and checked before it is installed.

### Is it safe?

- Orpheus only talks to MusicBrainz, the Cover Art Archive, LRCLIB, AcoustID (if you add a key) and, if you leave update checks on, the update file on this project's website. It sends no user ID and no statistics.
- It is free software (GPL-3.0-or-later). The full source of every release is attached to the release as `orpheus-<version>-source.tar.gz`.
- The setup includes these separate open-source programs: rsgain (ReplayGain), Chromaprint's fpcalc (audio fingerprints) and FFmpeg (an LGPL build, to check M4A audio). Licences and source links: `THIRD-PARTY-NOTICES.txt` in the install folder.
- To check your download, compare its SHA-256 (`Get-FileHash .\Orpheus-Setup-<version>-x64.exe` in PowerShell) with the one shown on the Releases page.

### Uninstall

*Settings → Apps → Installed apps → Orpheus → Uninstall.* It asks whether to remove your settings and saved scans too (they live in `%APPDATA%\Orpheus` and `%LOCALAPPDATA%\Orpheus`).

### Good to know

- Windows can't have `\ / : * ? " < > |` in file names; Orpheus writes `_` instead. Names like `CON` or `NUL` get an `_` added.
- Very long folder paths (over 259 characters) work, but some Windows programs can't open them; Orpheus warns you on the Review screen.
- A music library on a network share or another drive works. Orpheus copies, checks, and only then removes the original.
- If a program is playing or scanning a file, Orpheus waits a few seconds, then tells you which file is in use and leaves everything as it was.

## How updates work

* Orpheus looks at one small file, <https://collinnation.github.io/Orpheus/update/stable.json>, when it starts
  (*Preferences → Updates*, switch it off any time) and tells you if a newer version exists. It sends nothing
  but `User-Agent: Orpheus/<version>`: no ID, no statistics.
* That file is **signed** (Ed25519). The matching public keys are built into the app, and Orpheus ignores any
  update information, and refuses any installer, that does not verify. A hijacked download server or a
  tampered file can't make it install anything.
* On Linux, **your system's updater** installs updates: Flatpak, apt and pacman each verify their own signed
  repository (GPG). Orpheus itself only tells you a new version exists.
* On Windows, Orpheus downloads the installer, checks its SHA-256 and signature, and asks you before it runs.
  Nothing is ever installed without your click.

## Check a download yourself

Every release has `SHA256SUMS` and `SHA256SUMS.asc` (GPG signature by the release key, fingerprint in
`FINGERPRINT`): `gpg --verify SHA256SUMS.asc SHA256SUMS && sha256sum -c SHA256SUMS --ignore-missing`.

## License and source code

Orpheus is **free software**: GNU General Public License, version 3 or later. This repository holds only the
downloads and update feeds; **the complete source code of every release is attached to it** as
`orpheus-<version>-source.tar.gz` (with `LICENSE` and `THIRD-PARTY-NOTICES.md` inside), plus a signature.
Software bundled in the downloads (FFmpeg, rsgain, Chromaprint and others) and the Rust crates Orpheus is built from (`THIRD-PARTY-CRATES.md`) and where to get their
source is listed in `THIRD-PARTY-NOTICES.md`.

Copyright (C) 2026 Collinnation and Orpheus contributors. This program comes with absolutely no warranty.
