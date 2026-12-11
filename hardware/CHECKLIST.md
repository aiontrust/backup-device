# Before first power-up

Tick each one before moving on.

## Power

- [ ] **The computer's charger and bank:** both deliver the wattage the board asks for (check
      with a USB-C power meter).
- [ ] **Meter the 12 V trigger** from the bank's second port: a fixed 12 V (not 9, 15 or 20),
      correct polarity, before anything is connected.
- [ ] **Fuse in** on the 12 V side before the first connection.
- [ ] **Set and meter the 5 V converter** with nothing on it, then with a load.
- [ ] **One common ground:** the 12 V side, the converter, the ESP32, the relay, the fans.
- [ ] **The bank with only the watchdog running:** does it stay on, or switch itself off at
      low draw?
- [ ] **USB-C 5 V pigtails:** 5.1 kΩ on CC1 and CC2 to ground; polarity metered.
- [ ] **The board battery:** the bare board runs and charges Framework's battery outside a
      laptop; then pull the bank's cable while it's running: the deck keeps going.
- [ ] **The bank's pass-through:** plug the charger into the bank while it runs the deck,
      and see whether its output drops (it shouldn't matter with the board battery in).
- [ ] **The charging inlet:** charges with the lid shut; cap closed, it keeps water out
      (test with a hose before trusting it).
- [ ] **Each charger meters right:** wall, car and solar each give the deck the wattage they
      should.

## Backups

- [ ] **Before SATI holds anything:** snapshots running, a first backup on the travel drive.
- [ ] **The two keys are off the deck:** the backup password and the disk recovery key, on
      paper and on the iPhone.
- [ ] **A full restore** onto the spare SSD boots, and SATI, the radios and the hotspot come
      back as they were.

## The computer

- [ ] **Bench-test the computer outside the case:** boots, the memory, NVMe and Wi-Fi card
      are seen, Linux installs, the lid screen works over its one cable.
- [ ] **SATI runs:** `docker compose up --build`, the HUD at localhost:3000, a chat with
      Claude and one with the local model.
- [ ] **A model under load for 20 minutes,** and watch whether the CPU slows down from heat.
      Note tokens per second, watts and temperatures.

## USB

- [ ] **Count the bare board's USB-C slots,** and which charge and carry video, before
      buying cards and hubs.
- [ ] **Everything shows up at once:** `lsusb` lists every device (the travel drive plugged
      in) with the hubs on the 5 V rail, and nothing drops out under load (both ALFAs busy, the camera on, a backup
      running to the travel drive).
- [ ] **The ESP32's cable is data-only:** its 5 V wire cut, metered before plugging in.
- [ ] **No 2.4 GHz trouble** from the USB 3 hub: the hotspot and client stay steady with the
      travel drive copying.

## The hotspot

- [ ] **Check the ALFA can run a hotspot** before relying on it: `iw list` shows `AP` under
      "Supported interface modes" for its interface.
- [ ] **NetworkManager leaves it alone:** the hotspot ALFA listed in `unmanaged-devices`;
      the client ALFA still joins networks.
- [ ] **5 GHz on a non-DFS channel** (36-48 or 149-165), WPA2/WPA3, then an A16 joins and opens
      SATI's HUD with the deck's internet off.
- [ ] **With outside Wi-Fi on the client ALFA,** the A16 on the hotspot reaches the internet
      through the deck; turn the outside Wi-Fi off and the A16 still reaches SATI.

## The watchdog

- [ ] **Find the computer's power-button contacts** (on the board, or the button's cable).
- [ ] **Short them by hand first:** a short press should power on, about 5 s should force
      off. Only then wire the relay's COM/NO across them.
- [ ] **Flash and test the ESP32 with the computer unplugged:** AHT20 reads, relay clicks,
      fans speed up and slow down, button, OLED, NeoPixel, battery gauge.
- [ ] **GNSS fix:** outdoors or by a window, the module gets a 3D fix and the time; check
      the module's UART voltage (3.3 V logic) before wiring it to the ESP32. Then again
      under the printed top panel with the lid open.
- [ ] **Check whether the relay fires at boot** (active-low modules do) and invert the output
      in the firmware if so.

## Radios

- [ ] **Antenna on before power,** every time, on both RNodes. A LoRa radio powered without
      its antenna can be destroyed.
- [ ] **Flash both stock** and test on the desk before any custom build
      ([RETICULUM.md](RETICULUM.md)).
- [ ] **Same radio settings both ends:** frequency, bandwidth, spreading factor, coding rate.
- [ ] **Discovery and the bootstrap link:** with internet, `rnstatus` shows the bootstrap link
      up; after a while `rnstatus -d` lists discovered interfaces, the deck connects to 2,
      and the bootstrap link drops. Turn the internet off and on, or move, and see what
      comes back.
- [ ] **Phones go through the deck:** Sideband on each phone has no public gateway set.

## Meshtastic radio

- [ ] **Antenna on before power,** like the RNodes.
- [ ] **Its own frequency:** Meshtastic's US default (about 906.875 MHz) or another slot,
      never Reticulum's 915.000 MHz. With both transmitting, check the T-Beam still hears
      the A13's Heltec cleanly; if not, move the antennas further apart.
- [ ] **Sees the others:** the iPhone's radio, the camp node and the NAS show up in its node
      list (`meshtastic --nodes` over USB).
- [ ] **SATI answers and passes on:** a direct message from the iPhone gets SATI's answer;
      "to A13: test" reaches the A13 marked "from iPhone"; a message on the shared channel
      gets nothing.

## Netmap

- [ ] **Only on the deck:** the app answers on `127.0.0.1` and not from an A16 on the hotspot.
- [ ] **Every link shows:** an A16 on the hotspot, the A13 over LoRa and over Tailscale, SATI,
      the ESP32, and the Meshtastic nodes; unplug or switch off each one and watch it go amber,
      then grey.
- [ ] **A new device shows as new** until it's named.

## Security

- [ ] **Each kill switch:** off, the device is gone (`lsusb` doesn't list it; the camera app
      finds no camera; `rnstatus` shows the T-Beam down); on again, it comes back and `rnsd`
      and the Meshtastic link reconnect by themselves. The OLED shows each switch's position.
- [ ] **The deck's T-Beam has no cell in it,** so LORA off really is off.

- [ ] **Firewall before the first outside network:** from another device on the same
      network, a port scan of the deck finds nothing open, and the Hub shows the scan.
- [ ] **The hotspot reaches only what it should:** an A16 gets SATI's HUD, Reticulum and the
      TAK server, nothing else.
- [ ] **USBGuard:** a new USB stick is blocked until allowed; the keyboard, the radios and
      the ESP32 still work after a reboot.
- [ ] **Case switches:** with the deck locked and the computer off, open the lid; at the next
      boot the Hub shows it.
- [ ] **Respond actions undo:** block, slow down, kick off and lockdown each undo cleanly from
      the Hub.
- [ ] **Protections:** with "Stop probing" on, a dirbuster-style run from an A16 against SATI's
      HUD gets that A16 blocked for an hour; with it off, only an alert.
- [ ] **Quicksand:** an A16 sent into it gets slow, fake pages and can't reach the real HUD;
      every request shows on the Hub; a tripwire key typed into SATI's real device gate
      raises a critical alert.
- [ ] **Protocol 237:** from an A16, "break in" and walk ten levels: pages come back the same
      on a second visit, a second A16 gets a different maze, there's no exit, the Hub shows
      the depth and path, and the maze's container can't reach anything outside itself.
- [ ] **The Shining:** with the door set low for testing, reach the Gold Room from an A16:
      it's fast; "download the keys" and try to send something out; the download stalls,
      nothing leaves the container, the deck goes to Stand To, a fake key typed at SATI's real
      device gate raises a critical alert, and reconnecting lands back at the first login.
      Afterwards, the visit's photograph is on the Hub, complete, and survives the 30-day
      log cleanup.
- [ ] **Blitz:** Blitz from an A16 test attack; the other A16 and the A13 keep working; the
      deck shows Attention; stepping down goes to Parade rest and keeps the saved evidence.
- [ ] **Readiness levels:** joining a new network goes to Stand To and back to Parade rest
      after a quiet half hour; locking the deck goes to Stand To; the OLED and NeoPixel show
      the level.

## The case

- [ ] **The cable garage** holds the real charger, cable and car charger with the flap shut
      flush, and nothing rattles when the case is carried.

- [ ] **Measure every assumed dimension** before printing what depends on it: the case's
      inside, the computer's outline, cooler and ports, the screen's outline and thickness, the
      keyboard, the T-Beam's connector positions.
- [ ] **Print in ASA or PETG,** never PLA.
- [ ] **Test-fit each printed part** with the real board before fixing anything.
- [ ] **The screen before buying:** 1920 × 1080, one USB-C cable for video, power and touch,
      and its measured outline fits the measured lid with the camera strip above it.
- [ ] **The keyboard on the deck:** the touchpad's taps, two-finger scroll and drag all work
      on Linux; mock up the top panel in cardboard with the keyboard, both radios and the
      switches before drawing it in CAD.
- [ ] **Measure the lid** before choosing the screen: inside length and width, depth above
      the base rim, corner radius, the gasket's width, the hinge side. The design assumes
      about 281 × 208 mm of flat area and 31 mm of depth.
- [ ] **Hang the screen mount open** for a day, with the screen's weight on it, before
      trusting it.
- [ ] **Open and close the lid 20 times** with the screen cables in: no pinching, no strain
      on the connectors.
- [ ] **Lid-close test:** with the screen in the lid, the keyboard in the base and the
      antenna stowed, the lid closes with clearance; nothing presses on the screen.
- [ ] **Heavy use with the lid open;** closed is for light use only.

## The build

- [ ] **Shake test:** case shut, shake it; nothing rattles or moves.
- [ ] **Nothing shows but what you touch:** no board, hub or cable visible on the top panel.
- [ ] **Every cable labelled at both ends.**
- [ ] **The lid closes** with the antennas folded or off and a short drive in the port bay,
      and the hinge bundle doesn't pinch at fully open or fully shut.
- [ ] **The panel lifts out** on its service loop without unplugging anything.
