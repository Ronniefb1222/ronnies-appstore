<div align="center">

<img src="logo.svg" width="96" alt="">

# Ronnie's AppStore

**One app store for your terminal: Flathub and AppImages on any distro, plus the AUR and repos on Arch.**

[![Version](https://img.shields.io/github/v/release/ronniefletcher012-blip/ronnies-appstore?label=version&color=1abc9c)](https://github.com/ronniefletcher012-blip/ronnies-appstore/releases/latest)
![Platform](https://img.shields.io/badge/platform-Linux%20x86__64-1d99f3)
![Made with Rust](https://img.shields.io/badge/made%20with-Rust-f67400)

[Install](#install) · [Features](#features) · [Distros](#distros) · [Terminals](#terminals) · [Updates and safety](#updates-and-safety) · [Changelog](CHANGELOG.md) · [Uninstall](#uninstall)

<img src="main.png" width="900" alt="The main screen: popular apps with their logos on the left, details and a screenshot on the right">

</div>

## Install

For Linux on a 64-bit Intel or AMD PC. Update your system first, then run this in a terminal:

```sh
curl -Lo /tmp/ronnies-appstore https://github.com/ronniefletcher012-blip/ronnies-appstore/releases/latest/download/ronnies-appstore && chmod +x /tmp/ronnies-appstore && /tmp/ronnies-appstore --setup
```

Then open a new terminal window and type:

| Your system | Command |
|---|---|
| Arch-based | `yay` |
| Anything else | `appstore` |

On Arch, `yay` opens the app store only on its own. With anything after it, such as `yay -S firefox`, it works as it always has. If yay or Flatpak is missing, setup offers to get it for you.

## Features

| Feature | What it does |
|---|---|
| **Everything in one list** | Browse and search every source together, with logos, screenshots, votes and install counts |
| **Nothing hidden** | See the exact command before anything is installed, updated or removed |
| **Read before you build** (Arch) | Open an AUR app's build script, and see what changed in it before you update |
| **One update for everything** | Your system, Flatpaks and AppImages together, and the AUR on Arch |
| **Undo** (Arch) | Go back to an older version that's still saved on your PC |
| **Clean-up** | Clear out unused Flatpak parts and, on Arch, unused packages, old downloads and build files |
| **Keyboard or mouse** | Use whichever you like, and press `?` for the full list of keys |

<table>
<tr>
<td width="50%"><img src="search.png" alt="Search results from every source"><br><sub>Search every source at once</sub></td>
<td width="50%"><img src="confirm.png" alt="A window showing the command that will run"><br><sub>See what will run first</sub></td>
</tr>
</table>

## Distros

| System | Apps in the store | `u` also updates the system with |
|---|---|---|
| Arch, CachyOS, Garuda, EndeavourOS, Manjaro | AUR, repos, Flathub, AppImages | yay |
| Ubuntu 22.04+, Debian 12+, Mint 21+ | Flathub, AppImages | apt |
| Fedora 36+ | Flathub, AppImages | dnf |
| openSUSE | Flathub, AppImages | zypper |
| Bazzite, Silverblue, Kinoite | Flathub, AppImages | rpm-ostree |

Tested on CachyOS, Garuda, Ubuntu 22.04 and 24.04, Debian 12 and 13, and Fedora 42 and 44. The AUR only works on Arch-based systems. Some AppImages need FUSE 2, which newer systems leave out; on Ubuntu 24.04 it's `sudo apt install libfuse2t64`.

## Terminals

The app runs in any modern terminal. How the pictures look depends on which one you use:

| Terminal | Logos and screenshots |
|---|---|
| kitty, Konsole, Ghostty, WezTerm, foot | Full pictures |
| xterm | Full pictures when its sixel graphics are turned on, otherwise coloured blocks |
| Alacritty, XFCE Terminal, GNOME Terminal | Coloured blocks, because they can't show images |

It works inside tmux too, when tmux runs in kitty.

## Updates and safety

- **Updates itself.** It looks for a new version when you open it. The new one is used from the next time you open it.
- **Changelog.** After an update the app shows what's new. Every version is in the [changelog](CHANGELOG.md).
- **Signed.** Every update is signed, and one that doesn't match the signature is refused.
- **No surprises.** You see every command first, and yay, pacman and Flatpak ask again before they change anything.

AUR packages are made by users and aren't checked by Arch. Read the build script (`p`) before you install one.

## Uninstall

```sh
rm -f ~/.local/bin/ronnies-appstore ~/.local/bin/ronnies-appstore.old
rm -rf ~/.cache/ronnies-appstore
rm -f ~/.local/share/ronnies-appstore/{favourites.json,history.tsv,last-version}
```

Then remove the shortcut:

- **fish:** delete `yay.fish` or `appstore.fish` in `~/.config/fish/functions`
- **bash or zsh:** delete the part marked "Ronnie's AppStore" in `~/.bashrc` or `~/.zshrc`

---

<div align="center"><sub>Made by Ronnie Fletcher and Claude. Not connected with Arch Linux, Flathub or the yay project.</sub></div>
