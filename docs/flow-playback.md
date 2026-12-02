# Playback

The app already has a host, from [Wi-Fi setup](flow-wifi-setup.md) or from a previous success. The phone is on that LAN. Calls go straight to moOde's HTTP API. The [Pi service](pi-service.md) is not on this path.

Command names and the ones left unverified are in the [iOS app](ios-app.md) page. This page is the screen behavior.

- Opening the player reads the volume with `get_volume`. Moving the slider sends `set_volume` with an absolute level from 0 to 100.
- The play/pause button sends `toggle_play_pause`. A radio station comes back as `stop` rather than `pause`. The same button toggles it again.
- Source is a renderer moOde already exposes, switched with `renderer_onoff`, or a `play_item` path the app already has. There is no library browser in this version.
- If `set_volume` returns the alert that a renderer is active, the screen says the renderer owns the volume. The slider stays on the last value moOde reported.

If the host does not answer, the screen offers Setup again. It does not search the network.

## Checks

- A volume change matches the moOde web UI, and the reverse is true after the app re-reads `get_volume`.
- Play/pause matches the web UI for a file and for a radio station.
- Turning a renderer on shows up in moOde, and the next volume change returns the renderer-active alert.
- A stale address, after the speaker has moved and has not been set up again, fails clearly and returns the user to Setup.
