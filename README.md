# DS03-Nyx

Custom firmware for the F.Audio DS03 portable USB DAC. It is built around the ES9039Q2M DAC chip and the i.MX RT1052 processor, and it is free for DS03 owners. This release plays PCM only. DSD is not in this release. It is in development and will come in a later release.

Bench-tested: this firmware has been tested on a real F.Audio DS03 and works, and the DS02 bootloader has been tested on a real F.Audio DS02 and works. Both are fully safe to use.

## What it does

- Plays PCM audio from 44.1 kHz to 768 kHz, including 44.1, 48, 88.2, 96, 176.4, 192, 352.8, 384, 705.6, and 768 kHz.
- On-device user interface on the DS03 OLED screen, with a home screen, a menu, and DAC settings pages.
- The home screen shows the sample rate actually being played, so you can see what the device is receiving.
- Volume, sound modes, DAC filter shapes, and display settings, all adjustable on the device.
- Updates by dropping a file onto the DS03. No special software is needed for updates, and updates work from a phone.

## What it does not do yet

- DSD playback is not in this release. It is in development and will be added in a later release.
- Source code is not included. This release is binaries only.

## Requirements

- A F.Audio DS03.
- A USB-C cable.
- A phone or a computer.
- For updates, the bootloader must already be installed on your DS03. If it is not installed yet, use the first-install image once, as described below. After the first install, every later update is a file drop.

## How to install

There are two paths. The first install is done once. Every update after that uses the UF2 file.

### First install (one time)

The first install puts the bootloader and the firmware on the DS03 together. Do it once. After it, the bootloader stays on the device and you never need to install it again.

1. Download `meow-ds03-first-install-v268.bin` from this release.
2. Flash it to your DS03. This uses the same flashing route as restoring the stock firmware, either the F.Audio update tool or a SOIC-8 clip programmer. If you are unsure how to flash it, ask on the support thread linked at the bottom of this page before you start.
3. When the flash finishes, unplug the DS03 and plug it back in normally, without holding any button. It boots into the new firmware.

### Updates (every time after the first install)

An update is a file drop. The DS03 appears as a USB drive called DS03BOOT when you hold a volume button while plugging it in. You copy the update file onto that drive and the bootloader installs it.

1. Download `meow-app-v268.uf2` from this release.
2. Hold one of the volume buttons on the DS03 (volume up or volume down) and keep holding it.
3. While still holding the button, plug the DS03 into your phone or computer with the USB-C cable.
4. Release the button. A USB drive called DS03BOOT appears.
5. Copy `meow-app-v268.uf2` onto the DS03BOOT drive.
6. Wait. The DS03 screen shows the update progress, then DONE.
7. The DS03 reboots by itself into the new firmware. You can unplug it and use it normally.

Do not unplug the DS03 or interrupt power while the update is running.

## How to update from a phone (Android)

Updating from a phone needs no computer. You need a USB-C cable and a file manager app on the phone that can copy files to a USB drive.

1. Download `meow-app-v268.uf2` on your phone.
2. Hold one of the volume buttons on the DS03 and keep holding it.
3. While still holding the button, connect the DS03 to your phone with the USB-C cable.
4. Release the button. A drive called DS03BOOT appears on the phone.
5. Open your file manager, find the downloaded `meow-app-v268.uf2`, and copy it to the DS03BOOT drive.
6. Wait for the DS03 screen to show DONE.
7. The DS03 reboots by itself into the new firmware. Disconnect it and use it normally.

## Files in this release

| File | Size | SHA-256 | Use |
| --- | --- | --- | --- |
| `meow-app-v268.uf2` | 327,680 bytes | `155fa3434efcc0b864554e024cf36c1a5d439d4ac2fae45e830af5f38f065c9b` | Updates. Drop it onto the DS03BOOT drive. |
| `meow-diag-v68-app.bin` | 163,840 bytes | `c4737eb737a5c87e629224084cc8fd969d2c1a8b9be0551f159bf2324f9e3fb4` | The app binary itself, for reference or for recovery tools that take a raw binary. |
| `meow-ds03-first-install-v268.bin` | 212,992 bytes | `13e3bc63a212c8358f42e62e15d5b5976f1b0cbb0f05f625e622dd5b97b2d1e4` | First install only. It contains the bootloader and the app together. Flash it once. |

Check the SHA-256 hash of a file after you download it. If the hash does not match the one listed here, download it again.

## Version and changelog

Version v2.68.

- PCM only. This release offers PCM playback from 44.1 kHz to 768 kHz. DSD is not included.
- Full build. The diagnostic logging used during development is removed, so the firmware runs quietly.
- On-device UI. The home screen, menu, and DAC settings pages are included.
- OLED rate display. The home screen shows the sample rate actually being played.
- Sorted PCM rate list. The device advertises the PCM rates in ascending order.
- SYNC mode. The DAC runs in SYNC mode at all PCM rates in this release.

## Safety and disclaimer

This is unofficial community firmware. It is not affiliated with or endorsed by F.Audio. It has been bench-tested on real DS03 and DS02 hardware. Both work and are fully safe to use.

- Back up your stock firmware first, if you have not already. Keep that backup somewhere safe.
- Do not interrupt power during an update. Do not unplug the DS03 while the screen shows an update in progress.
- The bootloader is the recovery path. If an update fails, hold a volume button while plugging the DS03 in, and the DS03BOOT drive appears again so you can try the update again.
- If you are not comfortable flashing firmware, ask on the support thread before you start.

## Support

Questions and bug reports go to the diyAudio DS03 custom firmware thread: https://www.diyaudio.com/community/threads/custom-firmware-for-the-f-audio-ds03-es9039q2m-i-mx-rt1052-pcm-768khz-working-native-dsd-on-the-way.446308/
