# dot-files
Linux dot-files across all machines

Emulator: Ghostty
Font: JetBrains Mono

## cachyos
#### install
- btop
- claude-desktop
- difftastic
- discord
- docker
    - docker-buildx
    - docker-compose
- fish
- foliate
- ghostty
    - ghostty-nautilus
- git
- gnome-browser-connector
- gnome-extensions-app
- gnome-tweaks
- go
- google-chrome
- helix
- kew
- mpv
- obs-studio
- python3
- rust
- sbctl
- simple-scan
- syncthing
- ticktick
- ttf-jetbrains-mono
- typst
- xclip
- zed
- zellij

### special
- logseq

### gnome-extensions
- gTile
- AppIndicator
- Hot Edge

#### probationary
- d2
- picard
- zoom
- visual-studio-code-bin

## steps
- Add keyboard shortcuts
    - `Super+B` Browser
    - `Super+F` Files
    - `Super+T` Terminal
- Make CAPSLOCK an additional ESC with `gnome-tweaks`
- Remove `cachy-update` via `cachyos-hello`
- Add TorGuard VPN using WireGuard config
- Set up SMB connections to NAS
- Symlink `Logseq.desktop` and set up app 
- Copy `~/.config/monitors.xml` to `/var/lib/gdm/seat0/config/`
    - Set permissions with `sudo chown 60580:65534 monitors.xml`
- Load `fidelity-advisor` as unpacked Chrome extension
