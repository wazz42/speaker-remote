# speaker-remote

Remote controller for a portable connected speaker.

The speaker is a portable connected unit. Its 3D enclosure is made in the speaker-craft workplace. The core is a Raspberry Pi running moOde.

This repository covers two parts: the iOS mobile app and the service that runs on the Raspberry Pi.

## Purpose

The first version does two things. It sets the speaker’s Wi-Fi from the phone when the speaker moves to a new place, then controls moOde playback once the speaker is on the network.

## Components

- **iOS app.** Connects to the speaker and sends the commands for Wi-Fi setup and playback.
- **Raspberry Pi service.** Runs on the Pi, receives the Wi-Fi information, and applies it.

## Planned behavior

### Remote Wi-Fi setup over Bluetooth

When the speaker changes location, the user opens the app, connects to the speaker over Bluetooth, and sends the network name and password. The service on the Pi receives that information and applies the Wi-Fi configuration.

### Playback control

Once the speaker has joined the network, the app controls moOde playback: volume, play and pause, and source.

## Implementation plan

The first version is planned in [docs/overview.md](docs/overview.md). That page links the Pi service, the iOS app, and the two flows. No application code is in this repository yet.
