<div align="center">

<img src="logo.png" width="120" alt="">

# Ronnie's AppStore

**One app store for Linux and Android: Flathub, AppImages, the AUR and Arch repos on your PC, and F-Droid apps on your phone.**

[![Version](https://img.shields.io/github/v/release/Ronniefb1222/ronnies-appstore?label=version&color=1abc9c)](https://github.com/Ronniefb1222/ronnies-appstore/releases/latest)
![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Android-1d99f3)
![Made with Rust](https://img.shields.io/badge/made%20with-Rust-f67400)

[Install](#install) · [Features](#features) · [Devices](#supported-devices) · [Distros](#distros) · [Updates and safety](#updates-and-safety) · [Changelog](CHANGELOG.md) · [Handbook](https://github.com/Ronniefb1222/ronnies-appstore/releases/tag/handbook) · [Uninstall](#uninstall)

[![Request a feature](https://img.shields.io/badge/Request_a_feature-1abc9c?style=for-the-badge)](https://github.com/Ronniefb1222/ronnies-appstore/issues/new?title=Feature%3A%20&body=What%20would%20you%20like%20the%20app%20to%20do%3F%0A%0A) [![Report a bug](https://img.shields.io/badge/Report_a_bug-c0392b?style=for-the-badge)](https://github.com/Ronniefb1222/ronnies-appstore/issues/new?title=Bug%3A%20&body=What%20went%20wrong%2C%20and%20what%20were%20you%20doing%3F%0A%0A%0A%0AYour%20device%20and%20system%3A%20%0AApp%20version%3A%20)

<img src="main.png" width="900" alt="The main screen: today's featured app, categories, and popular apps with their logos and install counts">

</div>

## Install

### Linux

For a 64-bit Intel or AMD PC. Update your system first, then run this in a terminal:

```sh
curl -Lo /tmp/ronnies-appstore https://github.com/Ronniefb1222/ronnies-appstore/releases/latest/download/ronnies-appstore && chmod +x /tmp/ronnies-appstore && /tmp/ronnies-appstore --setup
```

It's then in your app menu as **Ronnie's AppStore**. In a new terminal window you can also type `yay` on Arch-based systems, or `appstore` on anything else.

On Arch, `yay` opens the app store only on its own. With anything after it, such as `yay -S firefox`, it works as it always has. If yay or Flatpak is missing, setup offers to get it for you.

### Android

For Android 8 or newer, 64-bit.

1. On your phone, download [**RonniesAppStore.apk**](https://github.com/Ronniefb1222/ronnies-appstore/releases/download/android/RonniesAppStore.apk)
2. Tap the downloaded file. If your phone says it can't install unknown apps, tap **Settings**, turn it on, and go back
3. If Play Protect warns you, tap **More details**, then **Install anyway**. It does that with new apps it hasn't seen before
4. Open **Ronnie's AppStore**. The first time, it downloads the app list, about 30 MB

Apps come from F-Droid and IzzyOnDroid. The app updates itself.

<picture>
<source media="(max-width: 700px)" srcset="https://github.com/user-attachments/assets/4c555521-a0dd-49c5-81bd-04c3b5c4f0e2">
<img src="https://github.com/user-attachments/assets/6549a248-f2ec-4d13-9a8d-1e6e01f738af" width="900" alt="The Android app: the front page, an app's own page, searching for music, and the menu with its colour themes">
</picture>

## Features

| Feature | What it does |
|---|---|
| **Everything in one list** | Browse and search every source together, with logos, screenshots, votes and install counts |
| **Real app pages** | A big screenshot, installs last month, who made it, and what it is, before you install |
| **Nothing hidden** | See the exact command before anything is installed, updated or removed |
| **Read before you build** (Arch) | Open an AUR app's build script, and see what changed in it before you update |
| **One update for everything** | Your system, Flatpaks and AppImages together, and the AUR on Arch |
| **AppImages on your Desktop** | Finds the GitHub page they came from, and swaps in the newest version |
| **Undo** (Arch) | Go back to an older version that's still saved on your PC |
| **Clean-up** | Clear out unused Flatpak parts and, on Arch, unused packages, old downloads and build files |
| **Themes** | 15 colour themes, light and dark, and a see-through one |
| **Light on your PC** | About 60 MB of memory in a normal window |
| **Keyboard or mouse** | Use whichever you like, and press `?` for the full list of keys |

<table>
<tr>
<td width="50%"><img src="search.png" alt="Search results from every source"><br><sub>Search every source at once</sub></td>
<td width="50%"><img src="page.png" alt="An app's own page, with its screenshot"><br><sub>Every app has its own page</sub></td>
</tr>
<tr>
<td width="50%"><img src="confirm.png" alt="A window showing the command that will run"><br><sub>See what will run first</sub></td>
<td width="50%"><img src="install.png" alt="An app being installed inside the app store"><br><sub>Install without leaving the app</sub></td>
</tr>
</table>

## Supported devices

| Device | Works? |
|---|---|
| Linux PC or laptop, 64-bit Intel or AMD | ✅ Yes |
| Android phone or tablet, Android 8 or newer, 64-bit | ✅ Yes |
| Raspberry Pi and other ARM computers | ❌ No |
| Windows | ❌ No |
| Mac, iPhone and iPad | ❌ No |

## Distros

| System | Apps in the store | **Update all** also updates the system with |
|---|---|---|
| Arch, CachyOS, Garuda, EndeavourOS, Manjaro | AUR, repos, Flathub, AppImages | yay |
| Ubuntu 22.04+, Debian 12+, Mint 21+ | Flathub, AppImages | apt |
| Fedora 36+ | Flathub, AppImages | dnf |
| openSUSE | Flathub, AppImages | zypper |
| Bazzite, Silverblue, Kinoite | Flathub, AppImages | rpm-ostree |

The desktop version has been tested on Ubuntu 24.04 and Fedora 44; it starts on Debian 12 too. The AUR only works on Arch-based systems. Some AppImages need FUSE 2, which newer systems leave out; on Ubuntu 24.04 it's `sudo apt install libfuse2t64`.

## Updates and safety

- **Updates itself.** It looks for a new version when you open it, and every half hour while it's open. Click **Restart to update** when it shows, or get the new one the next time you open it.
- **Changelog.** After an update the app shows what's new. Every version is in the [changelog](CHANGELOG.md).
- **Signed.** Every update is signed, and one that doesn't match the signature is refused.
- **No surprises.** You see every command first, and yay, pacman and Flatpak ask again before they change anything.

AUR packages are made by users and aren't checked by Arch. Read the build script before you install one.

## Uninstall

```sh
rm -f ~/.local/bin/ronnies-appstore ~/.local/bin/ronnies-appstore.old
rm -rf ~/.cache/ronnies-appstore
rm -f ~/.local/share/ronnies-appstore/{favourites.json,history.tsv,last-version,theme}
rm -f ~/.local/share/applications/ronnies-appstore.desktop ~/.local/share/icons/hicolor/256x256/apps/ronnies-appstore*.png
```

Then remove the shortcut:

- **fish:** delete `yay.fish` or `appstore.fish` in `~/.config/fish/functions`
- **bash or zsh:** delete the part marked "Ronnie's AppStore" in `~/.bashrc` or `~/.zshrc`

---

<div align="center">

<a href="https://slint.dev"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png" width="130" alt="Made with Slint"></a>

<sub>Made by Ronnie and Claude. Not connected with Arch Linux, Flathub or the yay project.</sub></div>
