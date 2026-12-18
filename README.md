# Claudeagotchi: releases

Signed, ready-built updates for the Claudeagotchi (a desk pet, and a play on
Tamagotchi: Clawd, a pixel Claude mascot, lives on a Waveshare
ESP32-C6-Touch-AMOLED-2.16 and shows what Claude Code is doing) and for the
small scripts that connect Claude Code on the computer to it.

This repository only holds release files. Claudeagotchis and computers that
already run it check the latest release here about once a day and install it by
themselves, but only after checking its digital signature: every release has a
`manifest.json` listing each file's SHA-256, signed with the project's private
key (`manifest.sig`, and the same signature as raw r||s in `manifest.p1363`).

Each release contains:

| File | What it is |
|---|---|
| `clawd-status-vX.Y.Z-full.bin` | Complete image to flash over USB at offset `0x0` (e.g. with https://espressif.github.io/esptool-js/) |
| `clawd-status-vX.Y.Z-ota.bin` | The app alone, for wireless updates |
| `*.ps1`, `*.cmd` | Windows hook scripts, installer and updater |
| `*.sh` | macOS / Linux hook scripts, installer and updater |
| `release-key.pub.pem` | Public key the updaters check signatures with |

A personal, non-commercial project. Clawd is Anthropic's Claude Code mascot, and
the name is a nod to Bandai's Tamagotchi.
