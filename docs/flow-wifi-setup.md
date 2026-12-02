# Wi-Fi setup

The speaker is on, moOde is up, and the phone is in Bluetooth range. The phone is on the network the speaker should join, or the user knows that network's name and password.

The [Pi service](pi-service.md) owns the steps on the speaker. The [iOS app](ios-app.md) owns the steps on the phone. [Playback](flow-playback.md) starts only after this flow returns an address.

1. The user opens Setup. The app scans and connects to the speaker advertisement.
2. The user enters the network name and password and confirms.
3. The app writes the network name, the password, then apply.
4. The service updates moOde's network configuration, deactivates the hotspot if it is holding `wlan0`, and activates the client connection through NetworkManager.
5. The service waits until `wlan0` has an IPv4 address, or the attempt fails.
6. Status notifies the phone. Joined includes the hostname and the address. The app stores them and opens the player. Failed stays on Setup and shows the reason.

A later reboot joins the same network with no phone involved. The profile lives in moOde's network configuration.

## Checks

- A wrong password notifies failed, the password is discarded, and a profile that already worked is left in place.
- If the speaker is already on that network, apply still returns the current address.
- After a success, the phone and the speaker are on the same LAN, and the player can call moOde.
