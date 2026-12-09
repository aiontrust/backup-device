# The Reticulum radios

Two RNodes (LoRa radios running Reticulum's RNode firmware), 915 MHz:

| Node | Board | Where | Connected by |
|---|---|---|---|
| The deck's node | LilyGO T-Beam, with NeoPixel, OLED, tactical antenna, printed case | On the deck's top panel | USB to the deck's computer |
| The A13's node | Heltec LoRa32 V3, bare, reflashed from Meshtastic | With the Galaxy A13, its own battery and case | Bluetooth to the A13 (Sideband) |

Two separate nodes, each with its own radio. The deck is the home base and the bridge; the
A13 with its Heltec is how the phone reaches it over LoRa when there's no Wi-Fi or mobile
data. Parts and prices: [BOM.md](BOM.md). Why Reticulum and
how the deck uses it: [../docs/DESIGN.md](../docs/DESIGN.md#radio-reticulum-over-lora).

## 1. Flash both boards stock first

On the deck (any Linux computer with Python works):

```bash
pip install rns            # gives rnodeconf; the guide asks for 2.1.0 or newer
rnodeconf --autoinstall    # asks which board, finds the port, writes the firmware
rnodeconf --info /dev/ttyUSB0   # check it took (the port may be /dev/ttyACM0)
```

- **The Heltec V3** goes from Meshtastic to RNode this way; Reticulum's hardware manual
  lists it as supported. Going back to Meshtastic later is a reflash with Meshtastic's web
  flasher.
- **Its Bluetooth:** the Heltec V3 is an ESP32-S3, which has Bluetooth LE only. Check that
  the RNode firmware turns on Bluetooth for this board and that Sideband on the A13 pairs
  with it before relying on it.
- **Antennas on before power.** A LoRa radio powered without its antenna can damage itself.

## 2. Test them on the desk

Before building anything: the T-Beam on the deck with Reticulum's config (below) and MeshChat
running; the Heltec paired with the A13 by Bluetooth, Sideband using it. Turn off Wi-Fi and
mobile data on the A13 and send a message to the deck. Then range outdoors.

## 3. Build the full T-Beam

Following Mark Qvist's guide on unsigned.io. Add one part at a time and test between each:

1. **The OLED.** The install guide's wiring for an external SSD1306 on the T-Beam: GND, Vin
   (power), SCL to pin 22, SDA to pin 21, RST to pin 13. Check the guide for which supply
   pin to use for Vin. If the screen stays dark, its I2C address may differ: `rnodeconf`
   takes `--display-addr`.
2. **The NeoPixel** status light, wired as the guide shows. It may need a custom firmware
   build; SATI's notes from the video say that build needed config changes and a resoldered
   connection.
3. **The antenna:** a tactical-style 915 MHz antenna with the right connector (the T-Beam
   uses SMA or an IPEX pigtail, depending on the version).
4. **The case:** a published T-Beam RNode design, printed with openings for the OLED, the
   NeoPixel, the USB port and the antenna.

Record what had to change (pins, firmware options, what was resoldered) here, so it can be
done again.

## The deck's config: it bridges

The deck is the bridge: Reticulum joins its T-Beam to its Wi-Fi and Tailscale, so a
LoRa-only radio and a Wi-Fi-only phone reach each other, and the deck, through it. In the
deck's `~/.reticulum/config`:

```ini
[reticulum]
  enable_transport = Yes      # pass traffic between its interfaces: this is the bridge
  share_instance = Yes

  # Personal infrastructure: find the local network and link up with it by itself.
  discover_interfaces = yes
  autoconnect_discovered_interfaces = 2   # Reticulum suggests 2-3 for a node like this
  required_discovery_value = 16           # only announces with enough proof of work
  # interface_discovery_sources = <hash>  # optional: only accept announces from these
  network_identity = ~/.reticulum/storage/identities/deck_network   # on the deck, never in git

[interfaces]
  [[T-Beam RNode]]
    type = RNodeInterface
    interface_enabled = True
    # The stable name survives replugging; find it with: ls /dev/serial/by-id/
    port = /dev/serial/by-id/usb-...
    frequency = 915000000
    bandwidth = 125000
    spreadingfactor = 8
    codingrate = 5
    txpower = 17

  [[Wi-Fi]]
    type = AutoInterface      # finds other Reticulum devices on the same network by itself,
                              # including phones on the deck's own hotspot
    mode = gateway            # faces your devices: finds paths for them

  [[Tailnet]]
    type = TCPServerInterface
    listen_ip = 100.x.y.z     # the deck's Tailscale address: only the tailnet can connect
    listen_port = 4242
    mode = gateway            # faces your devices too

  [[Bootstrap]]
    # A temporary way in when there's internet. Reticulum drops it once
    # autoconnect_discovered_interfaces is reached. Pick a current entry from
    # directory.rns.recipes or rmap.world when setting up.
    type = TCPClientInterface
    target_host = <from the directory>
    target_port = <its port>
    bootstrap_only = yes
```

**Checking discovery:** `rnstatus -d` lists the interfaces the deck has discovered;
`rnstatus -D <name>` prints one as a config entry. Read from Reticulum's manual (1.6.2) and
not yet run: check the exact spelling of `bootstrap_only = yes` (the manual describes it but
shows no example), that the deck's `rns` is new enough to have these options, and whether
the T-Beam should be `mode = roaming` since the deck moves (left at the default for now).
Nothing here sets `discoverable`, so the deck doesn't publish its own interfaces.

The A13 reaches the deck three ways, and Sideband uses whichever is up:

- **LoRa:** Sideband's RNode interface on the paired Heltec, with **the same radio settings**
  as the T-Beam (frequency, bandwidth, spreading factor, coding rate), or they won't hear
  each other.
- **Wi-Fi:** on the deck's own hotspot (or any shared network), found automatically.
- **Mobile data:** a TCP interface to the deck's Tailscale address, port 4242.

Notes:

- Higher spreading factor = more range, slower. 8 at 125 kHz is a middle setting; change both
  radios together.
- Keep power within the licence-free limits (FCC Part 15). Amateur-licence settings don't
  allow encryption, so they're out.
- **Phones point only at the deck.** Sideband on the A13 and the A16s gets the deck's
  interfaces (the Heltec, the hotspot, the deck's tailnet address) and no public gateway, so
  everything goes through the deck.
- On battery, bridging keeps Wi-Fi and the radio on. A switch in the deck's settings turns
  `enable_transport` off to save power; the deck still works as a plain node then.

## One program holds the radio

Only one program can open the T-Beam's serial port. `rnsd` (Reticulum's daemon) holds it as
the **shared instance** under systemd, and everything else (MeshChat, SATI's Reticulum
service) connects to `rnsd` instead of opening the radio itself.

MeshChat's web page uses port 8000 by default, which is also SATI's backend's port on the
deck, so start MeshChat on another port.

## MeshChat

[Reticulum MeshChat](https://github.com/liamcottle/reticulum-meshchat) (MIT): messages,
files and beta voice calls over Reticulum, as a web page. Works with Sideband and NomadNet.
Releases for Windows, Mac and Linux; from source it needs Python 3 and Node 18+:

```bash
git clone https://github.com/liamcottle/reticulum-meshchat
cd reticulum-meshchat
npm install --omit=dev && npm run build-frontend
pip install -r requirements.txt
python meshchat.py --headless   # then open it in the deck's browser
```

It uses the Reticulum config above for the radio; it has no RNode settings of its own.
