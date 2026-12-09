# Netmap: everything the deck is connected to, on one screen

A map of every device and link around the deck, live: the LoRa radios, the hotspot and the
phones on it, Tailscale, SATI, and the Meshtastic devices too. MeshChat's Network Visualiser
gave the idea, but it only sees Reticulum. Netmap sees everything the deck can.

Not built yet; this is the plan.

## What it shows

```
  RETICULUM SIDE                                      THE DECK
  A13 ── BLE ── Heltec V3 ~~ LoRa 915.000 ~~ T-Beam ── USB ──┐
  A16-1, A16-2 … ── Wi-Fi ── ALFA hotspot ───────────────────┤   rnsd (the bridge)
  A13 on mobile data ── Tailscale ───────────────────────────┤   SATI + its Reticulum service
                                                             ├── TAK server, MeshChat
                                     ESP32 watchdog ── USB ──┤   Netmap
  MESHTASTIC SIDE                                            │
  iPhone ── BLE ── its radio ~~┐                             │
  Camp node ~~~~~~~~~~~~~~~~~~~┼~~ LoRa ~~ Heltec V4 ── USB ──┘
  Apache NAS (Heltec V4) ~~~~~~┘

  ~~ radio    ── wire, Wi-Fi, Bluetooth or tailnet
```

The deck sits in the middle. Around it, two groups:

- **Reticulum:** SATI, the A13 and its Heltec, the A16s, anything on the hotspot or the
  tailnet running Reticulum.
- **Meshtastic:** the iPhone's radio, the camp node, the Apache NAS, and any other
  Meshtastic node in range.

Every device is a dot; every link is a line. The line's look says what kind of link it is,
its colour how healthy it is.

| Link | Line |
|---|---|
| LoRa, Reticulum | Solid, one colour |
| LoRa, Meshtastic | Solid, a second colour |
| Wi-Fi (the hotspot) | Dashed |
| Tailscale | Dotted |
| USB (radios, ESP32) | Short and thick, inside the deck |
| Bluetooth (phone to its radio) | Thin |

| Health | Means |
|---|---|
| Green | Heard recently, good signal |
| Amber | Weak signal, or not heard for a few minutes |
| Grey | Not heard for a long time (kept on the map until removed) |

**Tap a dot** for its details: name, what kind of device, how it's linked, signal (RSSI and
SNR for LoRa, signal strength for Wi-Fi), hops away, last heard, battery and position when it
sends them. For SATI: which model is active and whether it's healthy. For the deck itself:
battery, temperature and GNSS fix from the ESP32.

**Later:** a map view that puts dots with a position on the offline map, and a short history
(who came and went today).

## Why the deck needs a Meshtastic radio

Reticulum (RNode firmware) and Meshtastic are different languages on the same band. The
T-Beam and the A13's Heltec can't hear Meshtastic devices at all, so the deck gets one more
radio running Meshtastic, to see and talk to them:

- **A Heltec V4**, like the NAS's, flashed with Meshtastic, USB to the deck, on the top panel
  with its own 915 MHz antenna.
- **On a different frequency from Reticulum.** Meshtastic's default US channel sits at about
  906.875 MHz; Reticulum stays on 915.000 MHz. Two transmitters this close need their
  antennas as far apart as the top panel allows.
- **The iPhone** isn't a LoRa radio itself: it shows up through the Meshtastic radio it's
  paired with over Bluetooth.

**SATI is the go-between.** The two networks can't hear each other, so SATI answers the
iPhone over Meshtastic and passes messages between it and the A13 ("to A13: …"). Netmap shows
both sides and draws SATI as the link between them. The plan is in DESIGN, "SATI on
Meshtastic".

## How it's built

Two parts, both on the deck, in this repo (`software/netmap/`):

1. **The collector**, a small Python service under systemd. It asks each source what it can
   see every few seconds and keeps one list of devices and links. Read-only: it never sends
   on a radio or changes a setting.
2. **The app**, a page the collector serves on `127.0.0.1`, opened in its own window on the
   deck (a browser in app mode, so it looks and starts like any other app). The graph moves
   on its own like MeshChat's: dots push apart, links pull together.

SATI can read the same list from the collector, so you can ask SATI "who's on the network?"
and it answers from what Netmap sees. (That needs a small change in SATI, in its own repo,
later.)

**Where the collector looks:**

| Source | What it gives | How |
|---|---|---|
| Reticulum | Interfaces and their state, the path table (who, how many hops, through which interface), announces with LXMF names, LoRa RSSI and SNR; interfaces discovered nearby, which ones the deck connected to, and whether the bootstrap link is still up | Connects to `rnsd` as a client, like `rnstatus`, `rnstatus -d` and `rnpath` do |
| Hotspot | Each phone on it, its signal, how long connected; its IP and name | `iw dev <ALFA> station dump`, and the DHCP leases from `dnsmasq` |
| Tailscale | Devices on the tailnet, online or not, direct or relayed | `tailscale status --json` |
| Meshtastic | Every node the Heltec V4 has heard: name, SNR, hops away, last heard, battery, position | The deck's Meshtastic link (its node list) |
| SATI | Healthy or not, the active model | SATI's health endpoint on the deck |
| TAK server | Which ATAK phones are connected | The TAK server's client list |
| ESP32 | Battery, temperature, GNSS fix | The watchdog service on the deck |

Only one program can hold a serial port, so the collector opens neither radio: the T-Beam is
`rnsd`'s and the Heltec V4 is the Meshtastic link's. It asks them.

**Names.** Radios and phones report numbers (MAC addresses, Reticulum hashes, Meshtastic
IDs). A small file on the deck gives them names: "A13", "A16-1", "iPhone's radio",
"Camp node", "Apache NAS". It lives on the deck, not in git, since it lists the owner's
devices. Anything not in the file shows up as "new" until named, which also makes a
stranger on the hotspot easy to spot.

## Privacy and safety

- The app listens only on `127.0.0.1`: not on the hotspot, not on the tailnet. Showing it on
  a phone later would go through SATI's device gate.
- It shows positions, so it's as sensitive as the TAK server.
- Read-only: Netmap watches the network, it doesn't run it. Sending is SATI's job.

The [Security Hub](SECURITY-HUB.md) is a second view in the same window, using the same
collector and names file: Netmap shows what's connected, the Hub what's trying to get in.

## Order of work

1. Reticulum and the hotspot (the two the deck has from phase 3; phase 1 for the hotspot).
2. Tailscale, SATI, the ESP32.
3. The Meshtastic radio and its nodes.
4. The TAK server's clients; the map view.
