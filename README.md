# Ronnie's AppStore

An app store for your terminal. It puts the AUR, your Arch repos, Flathub and AppImages in one list, with real logos and screenshots.

![The main screen](main.png)

## Install

You need CachyOS, Garuda, EndeavourOS, Arch or another Arch-based system, on a 64-bit Intel or AMD PC. Update your system first, then run:

```
curl -Lo /tmp/ronnies-appstore https://github.com/ronniefletcher012-blip/ronnies-appstore/releases/latest/download/ronnies-appstore && chmod +x /tmp/ronnies-appstore && /tmp/ronnies-appstore --setup
```

If you don't have kitty or yay, it offers to get them for you.

Then open a new **kitty** window and type `yay`. With anything after it, `yay` works the same as always.

![Searching every source at once](search.png)

## Updates

It updates itself when you open it. It only accepts updates signed with the maker's key.

## What it does

- Search and browse apps from every source in one place
- Shows you the exact command before it installs, updates or removes anything
- Updates everything together: system, AUR, Flatpaks and AppImages
- Rolls back to an older version, and cleans up old files
- Works with the keyboard or the mouse; press `?` for help

## Remove it

```
rm -f ~/.local/bin/ronnies-appstore ~/.local/bin/ronnies-appstore.old
rm -rf ~/.cache/ronnies-appstore
rm -f ~/.local/share/ronnies-appstore/favourites.json ~/.local/share/ronnies-appstore/history.tsv
```

Then delete the yay shortcut: in fish that's the file `~/.config/fish/functions/yay.fish`, and in bash or zsh it's the part marked "Ronnie's AppStore" in `~/.bashrc` or `~/.zshrc`.

---

Made by Ronnie Fletcher and Claude, in Rust.
