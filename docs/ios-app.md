# iOS app

One app, two screens, no account. Setup runs first. The player opens once the speaker's address is known.

- Setup follows [Wi-Fi setup](flow-wifi-setup.md) and talks only to the [Pi service](pi-service.md).
- The player follows [playback](flow-playback.md) and talks only to moOde.

## Setup screen

CoreBluetooth: scan for the speaker, connect, write the network name and password, write apply, and wait for the status notify.

The user types the network name and password. Reading the phone's current Wi-Fi name is not part of this version.

On joined, the app stores the hostname and the IPv4 address and opens the player. On failed, it stays on this screen and shows the reason.

## Player screen

The stored address is the base URL. Requests go to moOde on the LAN. If the host does not answer, the screen offers Setup again. The app does not scan the LAN for a speaker.

## moOde HTTP API

Every playback call is an HTTP GET to `http://<host>/command/?cmd=...` on port 80. moOde's setup guide documents this endpoint and gives `cmd=get_volume` as the example. The handler does not ask for a login. Commands that need session state read the PHP session id from moOde's database, so the app does not keep a web UI cookie.

The commands below were read from `www/command/index.php` on `moode-player/moode` branch `master` (release line, moOde 10.3.7, 31 October 2026). Anything not in that file is marked unverified.

| Action | Command | Result |
| --- | --- | --- |
| Read volume | `get_volume` | `volume`, `muted` (`yes` or `no`) |
| Set volume | `set_volume` with a level from 0 to 100, or `-up N`, `-dn N`, `-mute` | `volume` and `muted`, or an alert while a renderer is active |
| Play/pause | `toggle_play_pause` | `state`: `play`, `pause`, or `stop` |
| Play a known item | `play_item` plus a moOde path (station, playlist, album, or track) | `info` |
| Renderer on or off | `renderer_onoff` plus one of `--bluetooth`, `--airplay`, `--spotify`, `--qobuz`, `--squeezelite`, `--roonbridge`, then `on` or `off` | `info`, or an alert if the argument is missing |

Arguments contain spaces, so the app encodes the query. `set_volume` returns an alert and leaves the level unchanged while a renderer is active. The player shows that instead of moving the slider.

`play_item` classifies the path itself: a value containing `RADIO` or `http` is a station, `.m3u` is a playlist, a value with no dot is an album, and anything else is a track.

Unrecognized commands are forwarded to MPD. `status` and `currentsong` are MPD commands, not named cases in the file, so the player may use them for the current track. The JSON field names of that passthrough were not copied here. Confirm them on a real player before binding the UI. Treat that part as unverified.

No command in the reviewed file lists library items or radio stations. This version does not browse the library. `play_item` is used only when the app already has a path.

Dedicated `play` and `pause` commands show up in the moOde 10.3.8 notes on the `develop` branch. They are not cases in the master file reviewed here. Use `toggle_play_pause`.
