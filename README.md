# NeonfallOS

Arch Linux and KDE Plasma dressed in neon — with Face ID for an ordinary webcam, hand-gesture control,
flip-card Alt+Tab, btrfs snapshots with one-click rollback and a game mode.

**Website:** https://benedsk-byte.github.io/neonfallos/
**Download:** https://sourceforge.net/projects/neonfallos/files/

## Features

- **Face ID** — unlock the screen with a regular webcam; a blink is required and videos shown on a phone or another screen are rejected. Your password always works.
- **Hand control** — move the cursor with your index finger, pinch to click, two hands to zoom.
- **FlipTab** — Alt+Tab where windows are dealt as cards and flip over to reveal live thumbnails.
- **Snapshots** — automatic btrfs snapshots before every update, rollback from Neonfall Center or the boot menu.
- **Games** — Steam + Proton, Heroic, GameMode, gamescope, a neon MangoHud overlay and an automatic game mode.
- **Neon everywhere** — boot splash, six login screens, glitch window animations, a dock, live wallpapers, a cyberpunk sound theme.
- **Drivers** — the installer detects the GPU and sets up NVIDIA (including hybrid laptops) automatically.
- **Signed updates** — NeonfallOS packages come from a signed pacman repository: [neonfallos-repo](https://github.com/benedsk-byte/neonfallos-repo).

## Verify the ISO

```sh
sha256sum -c neonfallos-1.0-x86_64.iso.sha256
gpg --import neonfall.asc        # key FE45D21744EE21844842575EBF05CDFABDAFFABD
gpg --verify neonfallos-1.0-x86_64.iso.sig
```

## License

NeonfallOS's own components are licensed under the [GNU General Public License v3.0 or later](LICENSE).
Arch Linux, KDE Plasma and other bundled software keep their own licenses.

## Bugs and ideas

Open an [issue](https://github.com/benedsk-byte/neonfallos/issues).

NeonfallOS is an independent project and is not affiliated with Arch Linux or KDE.
