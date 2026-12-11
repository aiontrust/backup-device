# backup-device

SATI's mobile home: a cyberdeck in an Apache 2800 case that runs
[SATI](https://github.com/aiontrust/ai-dev-assistant) in full and does everything a laptop
or PC would. When traveling, it's the only computer.

- **Runs SATI as it is,** online (Claude) and offline (local models, SQLite, the library).
- **A full Linux computer** with a screen in the lid, a keyboard on the top panel, and the
  computer, battery and fans on a lower deck.
- **Reticulum over LoRa:** the deck has its own T-Beam RNode and the A13 its own Heltec, so
  the phone reaches SATI with no network at all; the deck bridges LoRa, Wi-Fi and Tailscale.
- **Its own Wi-Fi:** a 5 GHz hotspot on a dedicated ALFA adapter, so phones reach SATI with no
  outside network; a second ALFA joins hotel or café Wi-Fi when there is one.
- **Kill switches:** guarded toggles that cut the camera, the mic, the LoRa radios, outside
  Wi-Fi and the hotspot in hardware.
- **ATAK over Reticulum:** positions and chat on a map, between the A13 and the deck, with or
  without a network.
- **An ESP32 watchdog:** power button, fans, temperature, battery, push to talk, status light.
- **Netmap:** every device and link on one screen, live: both LoRa networks, the hotspot and
  its phones, Tailscale, SATI. A Heltec V4 on Meshtastic lets the deck see the iPhone's radio,
  the camp node and the Apache NAS too.
- **SATI on Meshtastic:** SATI answers the iPhone over Meshtastic and passes messages between
  it and the A13 on Reticulum.
- **A Security Hub:** a firewall from day one, and one screen that shows who's trying to get
  in (hotel Wi-Fi scans, strangers on the hotspot, the case opened while away) and what to do.

(The name `backup-device` is from the first plan, when this was a backup.)

## Where things are

| | |
|---|---|
| [docs/DESIGN.md](docs/DESIGN.md) | What it is, the hardware, the software stack and the phases |
| [hardware/BOM.md](hardware/BOM.md) | Parts list with rough prices |
| [docs/ATAK.md](docs/ATAK.md) | Maps and positions over Reticulum |
| [docs/NETMAP.md](docs/NETMAP.md) | The network map app and every connection around the deck |
| [docs/BACKUP.md](docs/BACKUP.md) | Backups when the deck is the only computer |
| [docs/SECURITY-HUB.md](docs/SECURITY-HUB.md) | Watching for anyone trying to get in, and what to do about it |
| [hardware/RETICULUM.md](hardware/RETICULUM.md) | Building and setting up the two LoRa radios |
| [hardware/CHECKLIST.md](hardware/CHECKLIST.md) | What to check before first power-up |
| [docs/INTEGRATION.md](docs/INTEGRATION.md) | SATI on the deck: what lives where, and what SATI still needs |
| `software/` | The deck's own code (starts in phase 1) |

## Status

Design. No hardware bought, no code yet.
