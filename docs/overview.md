# Implementation plan

This repository will hold two pieces: an iOS app, and a small companion service on the Raspberry Pi. The speaker is a portable unit whose enclosure is made in the speaker-craft workplace. The Pi runs moOde. This plan is the first version only. It does not add code.

Two flows:

1. [Wi-Fi setup](flow-wifi-setup.md). The phone sends the network name and password over Bluetooth Low Energy. The [Pi service](pi-service.md) joins that network and tells the phone where the speaker is on the LAN.
2. [Playback](flow-playback.md). Once that address is known, the [iOS app](ios-app.md) calls moOde's existing HTTP API for volume, play/pause, and source.

The Pi service is only the setup path. After the speaker has an address, the phone talks to moOde directly.

## Assumptions

- One speaker and one iOS app.
- moOde 9 (Raspberry Pi OS Bookworm) or moOde 10 (Trixie), already installed and able to play audio.
- The Pi has built-in Wi-Fi and Bluetooth.

Out of this version: Android, more than one speaker, user accounts, and control from outside the local network. The enclosure and the moOde install are out of this repository.
