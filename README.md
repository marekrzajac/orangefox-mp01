# OrangeFox for the Minimal Phone (MP01)

An unofficial build of the **OrangeFox recovery** for the Minimal Phone MP01, with an e-ink theme:
black and white, outlined groups, big hold-to-confirm buttons, and a layout sized for the 600×800 screen.

> **Unofficial.** Not made by or affiliated with OrangeFox or Minimal Company.

| Files | Install | New backup |
|---|---|---|
| ![](screenshots/files.png) | ![](screenshots/install.png) | ![](screenshots/backup.png) |

| Installed | Restore | Format Data |
|---|---|---|
| ![](screenshots/install-done.png) | ![](screenshots/restore.png) | ![](screenshots/format.png) |

## What works
- Unlocks your data with your PIN (Minimal's Android 15 and nib os).
- Full backups and restores to the microSD card (super, data, boot partitions), with checksums.
- Installing zips (nib os, Magisk, nib gapps), Format Data, file manager, MTP.
- Magisk is built in: Fox Addons → Magisk.

## Install
1. Unlock the bootloader (Minimal's instructions).
2. `fastboot flash vendor_boot_a OrangeFox-R12.0_eink-MP01-r32-vendor_boot.img` (from [Releases](../../releases))
3. `fastboot reboot recovery`
To go back: flash your own saved `vendor_boot_a` image.

> The recovery lives in **vendor_boot**. The image is built on the MP01's own vendor_boot
> layout; flash only the image made for the MP01.

## Notes
- Uses your phone's own security chip to unlock data; nothing is written to protected partitions.
- When restoring a backup, untick **Vendor_boot** to keep this recovery.
- Keep **Micro SD** unticked in Wipe.

## Source
OrangeFox (fox_12.1) with our patches in [source/](source/) (GPL-3.0): the e-ink theme, full refresh
on page change, and the nib style (plus Format Data and decrypt fixes for the MP01).

## Credits
Made by [marekrzajac](https://github.com/marekrzajac), together with
[Claude Code](https://claude.com/claude-code) (Anthropic's AI coding assistant).

OrangeFox Recovery Project · TWRP · Magisk (GPL-3.0) · Phosphor Icons (MIT).
