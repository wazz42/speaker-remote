# Pi service

One long-running process beside moOde, started by systemd. It is a Bluetooth Low Energy peripheral. It applies Wi-Fi, then reports the LAN address. It does not serve playback and it does not replace moOde.

See [Wi-Fi setup](flow-wifi-setup.md) for the sequence and [overview](overview.md) for the split with the app.

## What the phone sees

The process advertises a fixed speaker name. One GATT service, four characteristics:

- Network name, write.
- Password, write.
- Apply, write. The phone writes this after the two fields.
- Status, read and notify. Values are waiting, joining, joined, or failed. Joined carries the hostname and the IPv4 address. Failed carries a short reason (unknown network, authentication failed, timed out).

Characteristic UUIDs are chosen when the service is written. This plan does not fix a byte layout.

The password characteristic is encrypted with LE Secure Connections. The process does not log the password and drops it after apply. The speaker has no display, so pairing is Just Works: the link is encrypted, and the phone is not authenticated beyond being in radio range. That matches a setup done next to the speaker.

The service keeps advertising after a successful join, so a later move can send a new network without reinstalling anything.

## Why NetworkManager

moOde 9 and 10 run on Raspberry Pi OS Bookworm and Trixie. On those releases, NetworkManager owns Wi-Fi profiles. wpa_supplicant still does the Wi-Fi handshake, but it does it under NetworkManager, and `/etc/wpa_supplicant/wpa_supplicant.conf` is not the live configuration. Writing that file would not join the network. moOde 8 on Bullseye, which used dhcpcd and hostapd directly, is out of scope.

moOde generates the NetworkManager profiles from its `cfg_network` table. The generator is `cfgNetworks()` in the moOde sources. Startup imports a Pi Imager `preconfigured.nmconnection` into that table and then calls `cfgNetworks()`. The hotspot profile is the file moOde writes at `/etc/NetworkManager/system-connections/Hotspot.nmconnection`. A connection created only with `nmcli` would come up, and a later moOde rewrite of those files could drop it.

The service therefore does three things, in order:

1. Update moOde's `cfg_network` row for the client interface and regenerate the profile with `cfgNetworks()`, the same function moOde uses to write its NetworkManager files.
2. If the hotspot connection is holding `wlan0`, deactivate it.
3. Activate the client connection and wait until `wlan0` has an IPv4 address, or the attempt fails.

Confirm the column names and the `cfgNetworks()` call against `www/inc/network.php` on the image before coding. The behavior above is from moOde's own startup and hotspot paths. It has not been run from this repository.

The Wi-Fi country is already set on the image. The service leaves it alone.

## After the join

Status is notified with the moOde hostname (default `moode.local`) and the `wlan0` IPv4 address. moOde already publishes that hostname with mDNS. The phone stores the notified address. `moode.local` is the fallback when the address has changed and the name still resolves.

Playback stays on moOde's HTTP API. See [playback](flow-playback.md).
