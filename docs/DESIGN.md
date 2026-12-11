# Design

## What it is

**SATI's mobile home.** When the owner travels, the cyberdeck is the only computer they
carry: it runs SATI ([aiontrust/ai-dev-assistant](https://github.com/aiontrust/ai-dev-assistant))
in full and does everything any laptop or PC would. It is not a backup and not a cut-down
SATI; it's where SATI lives on the road.

In an Apache 2800 case: the screen in the lid, the keyboard and the Reticulum radios on a
top panel, the computer, battery and fans on a lower deck underneath.

(The repository keeps its first name, `backup-device`, from when this was planned as a
backup.)

### Goals

1. **Runs SATI as it is:** its Docker setup, the HUD, the backend, the sandboxes, voice,
   memory and the library, from the ai-dev-assistant repository, unchanged.
2. **Works with the internet and without it.** Online: Claude, Neon, Google speech, as at
   home. Offline: a local model (LM Studio or Ollama), SQLite and the library, with no
   network at all.
3. **A full computer:** browser, files, terminal, editor, anything a Linux PC runs.
4. **Fast enough for local models:** 7-14B models at usable speed, so a strong integrated GPU
   and 32-64 GB of memory.
5. **The Reticulum bridge:** LoRa, Wi-Fi and Tailscale joined, so the phone reaches SATI
   with or without a network.
6. **Battery and mains:** a few hours of work on battery; full speed plugged in.
7. **Safe if lost:** the disk encrypted, keys revocable.

## How it fits together

```
 ┌───────────────────────────── the deck (Apache 2800) ─────────────────────────────┐
 │ LID          screen (the biggest that fits)                                      │
 │──────────────────────────────────────────────────────────────────────────────────│
 │ TOP PANEL    keyboard · T-Beam RNode (OLED, NeoPixel) · push to talk ·           │
 │              status OLED and light · mic · folding antenna                       │
 │──────────────────────────────────────────────────────────────────────────────────│
 │ LOWER DECK   computer (Linux, Docker: SATI) · NVMe · battery · 5 V rail ·        │
 │              ESP32 watchdog · USB hubs · speaker · fans                            │
 └──────────────────────────────────────────────────────────────────────────────────┘
      T-Beam ── LoRa ──▶ Heltec V3 RNode (the A13's own) ── Bluetooth ──▶ A13 (Sideband)
      ALFA hotspot (the deck's own Wi-Fi) ───────────────────────────────────────────▶ A13, A16s nearby
      Tailscale over outside Wi-Fi ─────────────────────────────────────────────────▶ phones anywhere
```

## The computer (to choose)

What it has to do: Docker with SATI's stack (backend, HUD, `docker-guard`, the sandboxes),
a desktop and browser, and local models at the same time. That means a modern x86 CPU, a
strong integrated GPU for the models, 32-64 GB of memory, an NVMe drive, Wi-Fi and
Bluetooth, a video output for the lid screen, and power from a battery.

**Not the ZimaBoard.** The ZimaBoard 2 (Intel N150, 4 cores, at most 16 GB, a weak GPU) suits
the Apache NAS's job (Docker and a small model for the library) but not SATI with 7-14B
models and a desktop on top.

Candidates:

| | Framework Laptop 13 mainboard, AMD Ryzen AI 300 | LattePanda Sigma | Minisforum BD795i SE |
|---|---|---|---|
| What it is | A laptop's mainboard, run on its own | A single-board PC | A mini-ITX motherboard |
| CPU / GPU | Ryzen AI 5 340 to AI 9 HX 370; Radeon 800M graphics (890M on the HX 370) | Intel Core i5-1340P, 12 cores; Intel Iris Xe (80 EU) | Ryzen 9 7945HX (mobile, desktop-class power); small Radeon graphics |
| Memory | **2 × DDR5-5600 SO-DIMM sockets, up to 96 GB** (bought with it or your own) | Up to 32 GB LPDDR5-6400 | Not read |
| Storage | M.2 2280 NVMe | 2 × M.2 NVMe (PCIe 4.0 and 3.0) | Not read |
| Wi-Fi | M.2 slot for a Wi-Fi card (left empty on the deck; see Wi-Fi) | M.2 E-key slot (AX210); card not included | Not read |
| Video | USB-C with DisplayPort; HDMI and DP expansion cards | HDMI 2.1, 2 × Thunderbolt 4, **internal eDP connector** | Not read |
| Power | USB-C PD | 19-20 V DC jack (5.5 × 2.5 mm), plus a USB-C input (PD not stated) | Not read |
| Extras | Its own fan and heatsink module; ports are Framework expansion cards in its USB-C slots (USB-C, USB-A, HDMI, DP, Ethernet, 250 GB and 1 TB storage, microSD, SD) | **ATmega32U4 with GPIO on board**; 2 × 2.5 GbE | 170 × 170 mm |
| Size | To measure | 146 × 102 × 24 mm | 170 × 170 mm |
| Price | **$849 for the AI 9 HX 370 board** (on sale from $999; $399 for the AI 5 340, $599 for the AI 7 350), December 2026 | To check (not on the product page) | $383.90 (sold out, December 2026) |
| Verified? | **Mostly:** price and the 890M from Framework's mainboard page; memory and expansion cards from Framework's configurator (checked by the owner). Still to confirm: how many USB-C ports the bare board has, and which charge and carry DisplayPort | Yes, LattePanda's spec page | Partly; its specs tab wasn't readable |

**Recommendation: the Framework mainboard with a Ryzen AI 9 HX 370 and 64 GB** (2 × 32 GB in
its two sockets, leaving room to go to 96 GB):

- The strongest graphics of the three for local models, and memory that can grow to 96 GB,
  which is what decides how big a model fits.
- **USB-C PD power**, so a 100 W USB-C power bank powers it directly: no 12 V conversion.
- **USB-C DisplayPort**, so a portable monitor in the lid can take video and power on one
  USB-C cable.
- A real laptop board: tuned for battery, with sleep, and designed to run cooled in a thin
  space.

The LattePanda Sigma is the alternative if a bare panel goes in the lid (its eDP connector
drives one directly) or if its on-board microcontroller should take the ESP32's place, at
the cost of 32 GB and weaker graphics. The BD795i SE is a desktop-class chip: too hungry for
a battery and weak graphics for models, so no.

**To measure on the chosen board:** tokens per second for 7B and 14B models in LM Studio
(Vulkan on AMD), watts idle and while answering, and temperature with the fans.

**Operating system:** Debian 13 or Ubuntu 24.04 (x86-64), a light desktop, Docker Engine,
full-disk encryption at install. On Linux, Docker reaches USB devices and the local network
directly, which Docker Desktop on Windows couldn't (see SATI's REMOTE.md).

## Inside the case: layered

Custom, designed here; none of the Apache NAS layout carries over (its router frame,
antenna array and cradle came from a repurposed AT&T BGW320). The NAS shares only parts: the
case, the ESP32 watchdog parts and the 5 V converter.

**Room** (from public Apache 2800 sizes; assumed until measured):

- Inside: about 302 × 229 mm (11.9 × 9 in).
- Base: about 104 mm (4.1 in) from the floor to the rim. Lid: about 31 mm (1.2 in) deep.

**The layers, bottom up:**

1. **Lower deck** (floor to about 70 mm): the computer with its cooler and its own battery,
   the NVMe, the bank, the 5 V converter, the ESP32 watchdog, the two USB hubs, the speaker and
   the cable garage. Heavy parts
   low and toward the hinge side, so the open case doesn't tip back.
2. **Air gap and fans** between the lower deck's parts and the panel.
3. **Top panel** (about 75-85 mm up, a removable printed plate): the keyboard, the T-Beam
   RNode (the deck's own node) with its OLED and NeoPixel showing, the push-to-talk button,
   the watchdog's status OLED and light, the mic, the Meshtastic Heltec V4, the antennas
   (the T-Beam's, the Heltec V4's and the hotspot's two Wi-Fi antennas) on mounts that fold
   flat, the row of kill switches, and both ALFA adapters underneath.
4. **Lid:** the screen and the camera above it.

**The cable garage:** a hidden compartment so the charging kit never gets left behind: the
two-port wall charger, a USB-C cable long enough to reach a wall socket, and the car charger.
It sits along the front of the lower deck, away from the computer's heat, under a flap in the
top panel that sits flush and closes with magnets, so it doesn't look like a door. Lift the
flap, take the cable out, plug it into the charging inlet and the wall. The charger is only
stored there, never used inside the closed case: it gets warm, and mains power stays
outside the deck. Size it around the real charger once it's chosen (a 140 W GaN charger is
roughly a 7 cm cube, to measure).

**The top panel comes out** for access to the lower deck: it rests on printed standoffs and
is held by magnets or a few thumb screws, with a service loop in the cables that cross it
(keyboard, radios, buttons).

**Fans and airflow:**

- Two 60-80 mm fans in the lower deck: one pulling air in at the front, one pushing it out at
  the back, across the computer's cooler. The computer keeps its own fan.
- Vent slots along the edges of the top panel let air in and out of the lower deck; hot air
  leaves upward through the open lid.
- **The ESP32 runs the case fans** by temperature (ESPHome's PWM fan control and the AHT20),
  so they're quiet when cool and fast when the model is working.
- **Lid closed, no air moves:** sleep or light use only. Running hard with the lid shut
  needs vents through the case wall (drilled, with dust filters), which ends the case
  being waterproof. Open question.

**Ports and charging:** two USB ports (one USB-C, one USB-A) sit in a recessed bay at the
back-right of the top panel, reached with the lid open, for the travel drive and anything you
plug in. Charging comes in
through one sealed USB-C inlet in the case wall, so it works with the lid shut.

### USB: every port counted

Eleven things talk to the computer over USB, plus the screen and the power:

| Device | Speed it needs | Kill switch |
|---|---|---|
| Lid screen (video and its power) | USB-C with DisplayPort | |
| Power in, from the bank | USB-C | |
| Hotspot ALFA | USB 3 | HOTSPOT |
| Client ALFA | USB 3 | WI-FI OUT |
| Webcam | USB 2 (fine on USB 3) | CAM |
| Travel drive, at the edge | USB 3 | |
| Spare port, at the edge | Either | |
| T-Beam | USB 2 (serial) | LORA |
| Meshtastic Heltec V4 | USB 2 (serial) | LORA |
| ESP32 watchdog | USB 2 (serial) | |
| Keyboard with trackpad | USB 2 | |
| Mic | USB 2 | MIC |
| Speaker | USB 2 | |

**The plan, for a board with four USB-C slots** (the Laptop 13 has four expansion slots; how
many the bare board has is still to confirm):

```
slot 1  USB-C card ── lid screen (video and power)
slot 2  USB-C card ── power in from the bank
slot 3  USB-A card ── hotspot ALFA, on its own port so the deck's network never shares a hub
slot 4  USB-C card ── USB 3 hub, 4 ports, powered from the 5 V rail
                        ├── client ALFA            (WI-FI OUT)
                        ├── webcam                 (CAM)
                        ├── edge ports: USB-C and USB-A, at the top panel's edge
                        └── USB 2 hub, 7 ports, powered from the 5 V rail
                              ├── T-Beam           (LORA)
                              ├── Heltec V4        (LORA)
                              ├── ESP32 watchdog
                              ├── keyboard
                              ├── mic              (MIC)
                              ├── speaker
                              └── one spare inside
```

- **Fast things on USB 3, slow things on USB 2.** The radios, keyboard and audio barely use
  any bandwidth, and keeping them on their own USB 2 hub leaves the USB 3 hub for Wi-Fi, the
  camera and the travel drive.
- **Both hubs are powered from the always-on 5 V rail,** not from the computer, so the ALFAs
  and radios get steady power. Together everything draws well under 3 A; the converter gives
  16 A.
- **The ESP32 gets a data-only cable** (its 5 V wire cut), because it's already powered from
  the 5 V rail. Two supplies on one board can fight each other.
- **The kill switches sit between each hub port and its device,** in that device's cable.
- **USB 3 is noisy on 2.4 GHz.** Keep the USB 3 hub and its cables away from the Wi-Fi
  antennas, and run the hotspot on 5 GHz (it already does).
- **The edge USB-C port takes Framework's own expansion cards,** since they're USB-C plugs:
  the Ethernet card plugs in there when a wired network is around.
- **If the bare board has fewer than four slots:** the hotspot ALFA moves onto the USB 3 hub
  first; the screen and power keep their own slots.

**Printed parts:** ASA or PETG, never PLA (it softens at about 60 °C in a closed case).
Measure every assumed dimension before printing what depends on it. CAD goes in `cad/` once
the computer, keyboard and screen are chosen and the case is measured.

### The screen fills the lid

The biggest screen that fits inside the lid.

- Flat area: about 302 × 229 mm inside, less about 10 mm clear of the gasket all round:
  about **281 × 208 mm**, less the rounded corners.
- Depth: about 31 mm, shared between the screen and whatever stands above the base rim when
  the lid closes (the keyboard on the top panel).

| Panel | Typical outline | Fits 281 × 208? |
|---|---|---|
| 10.1" 16:10, 1920 × 1200 | about 230 × 150 mm | Yes |
| **11.6" 16:9, 1920 × 1080** | about 270 × 170 mm | **Yes: the likely choice** |
| 12.3" 3:2 (tablet panel, 2736 × 1824 class) | about 267 × 189 mm | Just; most screen |
| 13.3" 16:9 | about 305 × 190 mm | No: too wide |

Two ways to build it:

1. **A thin portable monitor** (11.6", 8-10 mm, USB-C in): one USB-C cable for video and
   power from a Framework board. Recommended.
2. **A bare eDP panel** (3-4 mm): thinner, and the LattePanda Sigma drives one from its own
   connector; other boards need a driver board.

Points for the layout:

- A screen weighs about 300-500 g; its mount has to hold that with the lid open and the
  case carried, never touching the gasket.
- A thin pad on the screen's face keeps it off the keyboard when closed.
- The lid hinges at the back: the screen's cable runs along the hinge side with a loose loop
  that doesn't pinch. A thin flexible cable bends better than a round one.
- A stay or a strap holds the lid at about 100-110°.
- Closed, the lid's 31 mm holds the screen (8-10 mm), its pad and the keyboard's height
  above the rim: the keyboard has to be low profile, or the top panel sits lower.

**The pick: an 11.6" touchscreen portable monitor with one USB-C cable,** such as the
Wimaxit M1161CT V2. One listing gives it as 274.3 × 172.7 × 7.6 mm, which fits the lid's
281 × 208 mm with about 3 mm to spare each side and leaves about 35 mm above it for the
camera strip. Retail listings, not the maker's spec sheet, so before buying check:

- **1920 × 1080,** not 1366 × 768 (many cheap 11.6" screens are the lower one).
- **One USB-C cable for video, power and touch** (DisplayPort over USB-C), from the board.
- **Brightness:** listings for this size say about 220-300 nits: fine indoors and in shade,
  hard to read in full sun. A brighter one at this size would be better if one exists.
- **The real outline and thickness,** measured, against the measured lid.

**Why touch:** with the lid open you can tap SATI's HUD and Netmap directly, which saves
reaching for the touchpad, and it's the pointer when the keyboard is out.

### The keyboard

**Room on the top panel:** about 302 × 229 mm inside the case, less a few millimetres of
edge and vent slots, so about 290 × 215 mm to share between the keyboard and everything else
on the panel (the T-Beam, the Heltec V4, the kill switches, the OLED and light, push to talk,
the mic, the antenna mounts and the cable garage's flap).

**Height isn't the problem it looked like.** The panel sits about 20-30 mm below the rim, and
the closed lid leaves about 20 mm more above the rim once the screen (7.6 mm) and its pad
are in: about 40-50 mm in all. Any keyboard under about 25 mm tall fits, with room to raise
the panel if wanted.

**Width is.** Most compact keyboards with a touchpad are wider than the case (the ThinkPad
Compact USB Keyboard is 306 mm, too wide) or deep enough to crowd out the radios.

**The pick: Perixx PERIBOARD-510 H,** a small wired USB keyboard with a built-in touchpad
and scissor keys. Perixx lists it as 230 × 160 × 17-20 mm (its own page gives both), $44.99
(December 2026). That leaves a strip about 60 mm wide down one side for the T-Beam, the
Heltec V4 and the kill switches, and about 55 mm across the back for the OLED, the light and
the antenna mounts. Perixx lists Linux as "functional" rather than fully supported, so
check the touchpad's gestures on the deck. It also has two USB ports of its own, unused.

**If it feels too cramped:** a low-profile 60% keyboard (about 290 × 100 mm) with no
touchpad, using the touchscreen to point. More room for typing, less for the radios; the
panel layout would change.

Where everything goes is drawn to scale under "Build quality" below; the CAD is drawn once
the keyboard, screen and radios are in hand and measured.

### The camera

A webcam in the lid, above the screen, where a laptop's would be, for video calls:

- **A small bare USB camera board** (UVC, so Linux needs no driver; 1080p), set into a
  printed strip across the top of the lid. A thin USB cable runs beside the screen's cable
  along the hinge side.
- **A sliding shutter** printed into the strip: a quick way to block the lens without
  reaching for the kill switch.
- **It has no microphone of its own** (or its mic is left unused): the top panel's mic does
  calls, so there's one mic to switch off, not two.
- To measure: the board's size against the lid's depth beside the screen.

### Build quality: a clean deck, not a pile

The aim is a deck that looks built, not stuffed: clean like a finished product, solid like a
field case, and tidy inside when the panel comes out. The thing to avoid is the common
cyberdeck where every board, cable and adapter is visible and loose in the case.

![The top panel and lid, drawn to scale](images/panel-layout.svg)

*The top panel and lid at true proportions (sizes from listings and the case spec, to measure
before printing). Dashed blue: cables under the panel.*

**Look:** the tan Apache 2800 with black framing inside: every printed plate, the top panel,
the lid's bezel plate and the strips are black (ASA or PETG). One accent colour, used only
for what you act on (the kill switch guards, push to talk, the port bay's rim, the camera
shutter); everything else black. Labels are engraved or printed into the plates, never
stickers. It looks like a sibling of the Apache NAS (same case, same black framing), with its
own layout: keyboard and screen up front, switches and ports along the back.

**The top panel, front to back** (see the drawing):

- **Keyboard,** front-left, in a pocket so it sits flush with the plate: the Perixx
  PERIBOARD-510 H, 230 × 160 mm.
- **Side column,** about 60 mm wide on the right: windows for the T-Beam's OLED and the
  Heltec V4's screen, the radio light, push to talk, and the cable garage's flap at the
  front-right corner.
- **Back strip,** about 55 mm deep along the hinge: the five guarded kill switches in a row
  with their names engraved under them, the watchdog's status OLED and light, the mic grille,
  the four antenna mounts (T-Beam, Heltec V4 and the hotspot ALFA's two), and the port bay.

**Rules for the build:**

1. **Nothing loose.** Every part is screwed down: M3 screws into heat-set inserts in the
   printed mounts, never tape, glue or zip ties alone. Foam is padding only, never what holds
   a part. Before closing up, the shake test: hold the case shut and shake it; nothing
   rattles or moves.
2. **Only what you touch shows.** The radio boards, hubs, ALFAs and the ESP32 live under the
   panel. Their screens and lights show through windows cut in the plate.
3. **The ports are recessed.** The edge USB-C and USB-A sit in a bay set into the panel, with
   its rim in the accent colour and each port labelled, so plugs don't stick up past the rim
   and the lid closes over anything left plugged in (a short drive; a long cable comes out
   first).
4. **A bezel plate in the lid.** One black plate covers the whole flat area of the lid: an
   opening cut to the screen's active area, the camera strip with its shutter above it. The
   screen's own edges and its mount are hidden behind it.
5. **No cable crosses the top.** Cables run under the panel toward the back, in printed
   channels and clips along the back strip, with a service loop where the panel lifts out.
   The screen and camera cables run under the bezel plate down one side and cross the hinge
   in one bundle, in a braided sleeve, with a loose loop that doesn't pinch.
6. **Every cable labelled at both ends,** and coloured by job where it can be: power, USB
   data, antenna coax. A cable that's unplugged for service goes back where it came from.
7. **Antennas fold or come off before closing.** Their mounts sit along the hinge edge, where
   they're out of the way of the keyboard and clear of the lid when folded.

**Later, maybe:** an aluminium top plate, cut and anodised black, in place of the printed one,
once the layout is proven in plastic.

**What depends on measuring:** the screen's active area (for the bezel opening), the charger
(for the garage and its flap), the antennas folded under the closed lid, and the room under
the back strip for the cable channel. The drawing is updated, and the CAD drawn, once they're
measured.

## The ESP32 watchdog and companion

The computer has no pins for buttons, lights or fans, so an ESP32 does the physical side.
It uses the same parts as the Apache NAS's watchdog (an **ESP32-DevKitC-32UE**, a 5 V
relay, an AHT20), and runs from the always-on 5 V rail, so it stays alive while the computer
is off.

| Job | Parts | ESP32 pin |
|---|---|---|
| Power the computer on and off | A 5 V relay, COM/NO across the computer's power-button contacts (how to reach them depends on the board) | GPIO26 → relay IN |
| Temperature and humidity in the lower deck | AHT20 (I2C 0x38) | GPIO21 SDA, GPIO22 SCL, 3V3 |
| Case fans | Two 4-pin PWM fans | PWM out on a free GPIO each; tach in optional |
| Push to talk | A button on the top panel, to GND | GPIO27, internal pull-up |
| Status light | One NeoPixel on the top panel | a free GPIO, e.g. GPIO25 |
| Case opened (for the Security Hub) | Two magnet (reed) switches, one on the lid, one on the top panel, to GND | e.g. GPIO32 and GPIO33, internal pull-ups |
| Kill switch positions (read only) | The second pole of each kill switch | GPIO34, 35, 36, 39 and one more free pin; input-only pins, so external pull-ups |
| Status screen, always on | 0.96" SSD1306 OLED, same I2C bus | GPIO21/22 |
| Battery gauge | INA219 or INA226, same I2C bus | GPIO21/22 |
| Position and time | A UART GNSS module with a patch antenna (u-blox M8/M10 class, or a Quectel L76K / ATGM336H), under the top panel with sky view when the lid is open | GPIO16 RX ← module TX, GPIO17 TX → module RX (UART2), 3V3 |

**Watchdog behaviour** (check on the bench):

- **Power on:** relay closed 0.5 s, a short press of the power button.
- **Hung:** if the computer stops answering on USB serial for a few minutes, hold 5 s (force
  off), wait, then 0.5 s to start it again.
- **Battery low:** ask the computer to shut down cleanly; force off if it hasn't after a
  minute; don't restart until charged.
- **Too hot:** fans to full; tell the computer (SATI can unload the model); force off if it
  keeps climbing.
- **Before wiring the relay:** short the power-button contacts by hand to confirm a short
  press starts it and a long one forces it off.

**Talking to the computer:** USB serial, short text lines both ways: `btn ptt down`,
`bat 14.8V 2.1A 71%`, `env 41.5C 30%`, `fan 60%`, `gps 3D 40.7128 -74.0060 12m`,
`time 2026-12-08T15:04:05Z`, `case lid open`, `lock on`, `led thinking`,
`oled <line 1>|<line 2>`, `ping`. A small service on the computer passes push to talk to SATI's HUD and shows SATI's
state on the light and OLED.

**GNSS:** ESPHome's `gps` component reads the module on UART2 and its `time` platform takes
the time from it, so the deck has its position and the right clock with no internet. It
needs sky view: the top panel is plastic, so a fix comes with the lid open; with the lid
closed the last fix is kept. The module draws about 30 mA.

**Firmware: ESPHome**, in this repo's `firmware/companion/`. The watchdog logic (relay,
limits, fans) runs on the ESP32 itself, so it works with the computer off or hung. The
ESP32's Wi-Fi stays off; it talks over USB serial through ESPHome's `uart` component with
its logger moved off that port. To try on the bench first.

The RNodes are ESP32 boards too, but run RNode firmware, which takes the whole board.

## Power

Depends on the computer. For the recommended Framework board:

```
wall, car or sun ──▶ charging inlet on the case wall (USB-C, sealed cap)
                          │
                          ▼
                     battery bank (99 Wh, pass-through) ──▶ computer (USB-C PD, up to 100 W)
                          │                                  ├── its own battery on the board (the buffer)
                          │                                  └── lid screen (USB-C from the computer)
                          │
bank's second port ── USB-C PD trigger, 12 V ── fuse ── 5 V converter (always on) ──┬── ESP32 watchdog, relay
                                                                                    ├── case fans
                                                                                    ├── both USB hubs
                                                                                    └── USB charging ports for the phones and the A13's Heltec
```

- **The battery:** a USB-C PD bank of just under 100 Wh (the airline limit) with two USB-C
  outputs, one of 100 W for the computer, and pass-through charging (it runs the deck while
  it charges). Carry a second for a long day.
- **A battery on the board itself, as a buffer (decided).** The bare mainboard has no battery, so
  anything that interrupts its USB-C power for a moment shuts it off hard: swapping banks,
  plugging a charger into a bank (many banks drop their output for a second when they do),
  or a cloud over a solar panel. Framework's own Laptop 13 battery plugs straight into the
  board's battery connector and rides through all of that, like a laptop, and adds hours.
  **To check before relying on it:** that the board runs and charges its battery outside a
  laptop, the battery's capacity, size and price. If it can't, the fallback is a bank that
  truly never drops its output, and shutting down before a swap.
- **The always-on 5 V rail** comes from the bank's second port through a 12 V trigger and
  the same DFRobot DFR1202 converter as the NAS, so the watchdog and fans keep running when
  the computer is off. One common ground; a fuse on the 12 V side.
- **Some banks switch off at low draw,** which would cut the watchdog while the computer is
  off. Check the chosen bank with only the ESP32 running.
- **One charging inlet** on the case wall, a panel-mount USB-C socket with a sealed cap,
  wired to the bank's input. The deck charges with the lid shut; with the cap closed the
  case stays weatherproof. It's the one hole cut in the case.

**Charging anywhere:**

| Where | How | Notes |
|---|---|---|
| Wall | A two-port GaN USB-C charger, 140 W or more: one port to the deck's inlet (100 W), the other to a spare bank or the phones | One 100 W charger can't run the deck and charge a bank at full speed together |
| Car | A 100 W USB-C PD charger in the 12 V socket, to the inlet | Engine running, so the car's battery isn't drained |
| Sun, at camp | A folding 100 W panel with a USB-C PD output, best to a spare bank in the sun, swapped in when full | About half its rating in real sun; a few hundred Wh on a good day, enough for a day of light use |
| Plane | Banks under 100 Wh, in carry-on, never checked | The board's own battery travels inside the deck |

The deck's own USB ports (from the always-on 5 V rail) charge the phones and the A13's
Heltec, slowly, even with the computer off.

**Power budget** (estimates; measure on the real board):

| Load | Typical | Peak |
|---|---|---|
| Computer (Ryzen AI 300 class) | 8-15 W light use | 45-60 W with a model answering |
| Screen, 11.6" | 4-6 W | 8 W |
| Fans (2) | 1-2 W | 4 W |
| USB hubs, keyboard, mic, speaker | 1-2 W | 3 W |
| T-Beam, ESP32, sensors, OLEDs | 1 W | 3 W |
| Two ALFAs (hotspot and client) | 2 W | 4 W |
| Camera (when on) | 0.5 W | 1 W |
| **Total** | **about 17-29 W** | **about 83 W** |

About 4-6 hours of light use on a 99 Wh bank, more with the board's own battery (to
measure); much less with a model working hard. Heavy
model work is best plugged in.

## Wi-Fi: the deck's own network

The deck has to be self-sufficient, so it **makes its own Wi-Fi network** and doesn't wait for
someone else's. Phones (the A13, and Wi-Fi-only Galaxy A16s for testing) join it and reach
SATI, Reticulum and ATAK with no internet at all.

**Two radios, one job each:**

| Job | Radio | Why |
|---|---|---|
| **The deck's hotspot** (access point) | **ALFA AWUS036ACM** (MediaTek MT7612U), USB, two 5 dBi antennas on RP-SMA | The standard pick for a Linux 5 GHz hotspot in morrownr's USB-WiFi guide ("excellent for 5 GHz AP mode", "very solid, stable"); its driver has been in Linux for years; about 2 W (400 mA at most). 2.4 and 5 GHz, Wi-Fi 5: enough for phones. |
| **Joining outside Wi-Fi** (hotel, café) for internet | **A second ALFA AWUS036ACM**, USB, its antennas under the top panel | The same proven adapter, so spares swap; and being USB, it can sit behind a kill switch, which a card inside the board can't. The board's M.2 Wi-Fi slot stays empty: no radio in the deck that can't be switched off by hand. |

- **Why two:** one radio can run a hotspot and join a network at the same time only on the
  outside network's channel, so when that network changes channel or drops, the hotspot
  drops too. With its own radio, the deck's network never depends on anything outside.
- **When outside Wi-Fi is there,** the deck shares its internet with the phones (NAT from the
  client ALFA to the hotspot), and Tailscale and Claude work as at home. **When it isn't,**
  everything on the deck still works over the hotspot.
- **Settings:** 5 GHz on a non-DFS channel (36-48 or 149-165 in the US), WPA2/WPA3, a 2.4 GHz
  fallback for devices that need it. `hostapd` runs the hotspot; NetworkManager is told to
  leave the hotspot ALFA alone (`unmanaged-devices=interface-name:<its name>`) and manages the
  client ALFA.
- **Reticulum** finds the phones on the hotspot by itself (its AutoInterface), so Sideband on
  any phone on the deck's network reaches SATI with no setup.
- **Antennas:** the hotspot ALFA's two antennas mount on the top panel next to the T-Beam's,
  upright when in use; both adapters sit under the panel on short USB cables, the client's
  antennas under the plastic panel (Wi-Fi passes through it).
- **No Bluetooth on the deck.** Nothing needs it: the keyboard is USB and the A13 pairs with
  its own Heltec, not the deck.

**Not for the hotspot:**

- **Intel cards** (AX200, AX210, BE200): from what's widely reported, Linux lets them run a
  hotspot on 2.4 GHz only, not 5 GHz. Not confirmed from morrownr's pages, which don't cover
  Intel. Fine for joining networks.
- **Realtek Wi-Fi 6 and 7 USB adapters:** morrownr's guide says to avoid them.
- **6 GHz (Wi-Fi 6E/7) hotspots:** blocked in the US for USB adapters by Linux's regulatory
  rules, so Wi-Fi 6E/7 gains nothing for the hotspot.
- **Second choice:** the Netgear Nighthawk A9000 (MediaTek MT7925, Wi-Fi 7). Despite "Windows
  only" on the box, morrownr lists it working on Linux with hotspot mode and hotspot plus
  client on one channel, but it needs a recent kernel (6.12 with a backported fix, or 6.18+)
  and costs about $85.

### The phones

Wi-Fi-only phones, no carrier service:

- **The A13:** the handheld, with its own Heltec RNode for LoRa (see Radio).
- **Galaxy A16 5G** (Straight Talk, $39.88), one or several for testing, on Wi-Fi only. Each
  runs Sideband, ATAK-CIV and SATI's HUD in the browser. The A16 has its own GPS; without a
  SIM, its first fix after a while off can take a few minutes outdoors.
- **Each phone has its own identity:** a SATI device key (`devices add <name>`) and a
  Reticulum identity on SATI's approved list, so a lost phone is cut off with
  `devices revoke` without touching the others.

## Radio: Reticulum over LoRa

The same plan as SATI's REMOTE.md ("Off the grid: Reticulum over LoRa"), on the deck.
Reticulum, not Meshtastic: Python like SATI, encrypted end to end with identities, and it
runs over LoRa, Wi-Fi or the internet alike. Details:
[../hardware/RETICULUM.md](../hardware/RETICULUM.md).

**Two nodes, each with its own RNode, 915 MHz (US):**

1. **The deck's node:** a LilyGO T-Beam with an Adafruit NeoPixel, a small OLED, a
   tactical-style antenna and a 3D-printed case, following Mark Qvist's guide on
   unsigned.io, on the top panel, USB to the computer. (The deck's position comes from the
   GNSS module on the ESP32, not from the T-Beam.)
2. **The A13's node:** a bare Heltec LoRa32 V3 reflashed from Meshtastic to RNode, paired
   with the A13 by Bluetooth. The A13 is a separate node with its own radio: it stays with
   the phone, not in the deck, so the phone reaches the deck over LoRa when away from it.

**A third radio, on Meshtastic:** a Heltec V4 (like the NAS's) on USB, on its own frequency
away from Reticulum's. The iPhone's radio, the camp node and the Apache NAS's Heltec V4 are
all Meshtastic, which RNodes can't hear. With it, the deck sees them on Netmap and SATI
answers and passes messages for them (below).

**On the deck:**

- `rnsd` holds the T-Beam as Reticulum's shared instance; everything else connects to it.
- **SATI's Reticulum service** (planned in SATI's REMOTE.md) runs on the deck beside Docker,
  so messages to SATI's LXMF address get answers from SATI, from whichever model is active.
  Only approved identities; over LoRa, chat and status only.
- **MeshChat** is the deck's messaging app, in the browser, on a port other than SATI's 8000.
- **The deck is the bridge** (`enable_transport = Yes`): LoRa, Wi-Fi and Tailscale joined,
  so the A13 reaches SATI over LoRa (through the Heltec), Wi-Fi, or mobile data
  (Tailscale). On battery, bridging is a switch, since it keeps Wi-Fi and the radio on.

**How a message travels.** SATI has its own Reticulum identity and LXMF address, separate
from the deck's radio and from the owner's MeshChat identity. SATI's backend runs on the deck,
so its Reticulum service reaches the radio without any network in between:

```
SATI's backend ─▶ SATI's Reticulum service (SATI's own address)
                    ─▶ rnsd on the deck (the bridge)
                         ├─▶ T-Beam on USB ── LoRa ──▶ Heltec ── Bluetooth ──▶ A13 (Sideband)
                         ├─▶ Wi-Fi ─────────────────────────────────────────▶ A13 on the same network
                         └─▶ Tailscale ─────────────────────────────────────▶ A13 on mobile data
```

Replies come back the same way. Reticulum picks whichever path is up; Sideband on the A13
addresses SATI the same way every time. That's why the deck needs the RNode on USB on one
side and Wi-Fi and Tailscale on the other.

**What LoRa is for:** short text, status and positions (roughly 1-20 kbit/s), not voice.

### The deck is personal infrastructure

Reticulum's own advice ([reticulum.network/connect](https://reticulum.network/connect.html),
"Build Personal Infrastructure"): don't connect every phone and computer straight to a public
gateway. Run your own Transport Node, connect your devices to it, and let it find and link up
with the local network around it. Their example is a home node that sits still. Here the deck
is that node, and the home goes where you go.

**Your devices connect only to the deck.** SATI, the A13, the A16s and MeshChat reach
Reticulum through the deck (its LoRa radio, its hotspot, its tailnet), never through a public
gateway of their own. The deck is the one door between your devices and everyone else.

**The deck connects to the wider network for you:**

1. **Discovery on.** The deck listens for other people's Reticulum interfaces that are
   announced nearby or across the network, checks them, and connects to a few of them by
   itself: 2 or 3, which is Reticulum's suggestion for a node like this.
2. **A bootstrap link to start.** When there's internet, a TCP link to a wider Reticulum
   network (picked from the community directories Reticulum points to, such as
   directory.rns.recipes) gets the deck in. It's marked `bootstrap_only`: once the deck has
   connected to enough discovered interfaces, Reticulum drops the bootstrap link by itself,
   and traffic goes through local paths run by real people instead of a distant server.
3. **With no internet,** none of this is needed: LoRa, the hotspot and the tailnet keep
   working exactly as above.

**Because the deck moves,** this happens again at every new place: at a new camp or town it
finds what's local there. Whether the bootstrap link comes back by itself when the
discovered links fade (say, after driving away) isn't said in Reticulum's manual: to test.

**The deck stays quiet about itself.** It connects to interfaces others publish, but doesn't
publish its own for now: a published interface can carry a location, and the deck travels
with you. Whether to publish at a fixed camp is an open question.

**Only checked interfaces.** Discovery accepts announces that carry enough proof of work
(`required_discovery_value`), optionally only from sources you trust, and the deck never
turns on the option that connects to anything announced. The deck gets its own network
identity for signing, kept on the encrypted disk, never in git.

The config is in [../hardware/RETICULUM.md](../hardware/RETICULUM.md#the-decks-config-it-bridges).

### SATI on Meshtastic: answering and passing messages across

Reticulum and Meshtastic can't hear each other, so SATI is the go-between. Reticulum stays
SATI's main network; Meshtastic is the second door, for the iPhone, the camp node and the
NAS.

**SATI answers on Meshtastic.** Send SATI a direct message from the iPhone (through its
Meshtastic radio) and SATI answers from whichever model is active, the same as over
Reticulum: chat and status only, approved devices only.

**SATI passes messages across.** Start a message with who it's for and SATI carries it to
the other network:

```
iPhone ─BLE─ its radio ~~ Meshtastic ~~ Heltec V4 ─USB─ deck
   "to A13: back at camp by 6"
        ─▶ SATI ─▶ its Reticulum service ─▶ rnsd ─▶ T-Beam ~~ LoRa ~~ Heltec V3 ─BLE─ A13
                                                  (or Wi-Fi, or Tailscale)
   A13 answers "to iPhone: ok" and it comes back the same way
```

- The message arrives marked with who sent it ("from iPhone: back at camp by 6").
- Only between approved devices on both sides, named in the deck's names file (the same one
  Netmap uses), so "to A13" and "to camp" mean something.
- **Direct messages only.** SATI never answers on, or copies, a shared Meshtastic channel,
  and never bridges whole channels to Reticulum: anything on a channel can be read by anyone
  with its key, and the airtime would swamp LoRa.
- **Short.** A Meshtastic text holds about 200 characters, so SATI keeps replies short and
  splits a longer one into a few parts at most.
- Positions don't cross automatically. Later, maybe: the iPhone's position on the ATAK map.

**How it's wired:**

- **The deck's Meshtastic link** holds the Heltec V4's USB port, the way `rnsd` holds the
  T-Beam, since only one program can hold a serial port. SATI and Netmap both connect to it.
  A small deck service in this repo (`software/meshlink/`), using the `meshtastic` Python
  library.
- **SATI's Meshtastic side** sits beside its Reticulum service and shares its approved list,
  replies and the passing-across rule. It's SATI's code, in ai-dev-assistant, since it would
  help SATI on any computer with a Meshtastic radio.

**Privacy:** Meshtastic's direct messages are encrypted to the receiving node (firmware 2.5
and newer; to confirm when the radios are flashed). Passing a message across, the deck reads
it and sends it on encrypted the other side's way: the deck sees the text, which is fine as
it's yours, but nobody along the way does.

### Netmap: every connection on one screen

An app on the deck that draws every device and link live: both LoRa networks, the hotspot
and each A16 on it, Tailscale, SATI, the ESP32, and the Meshtastic nodes. Like MeshChat's
Network Visualiser, but not only Reticulum. Read-only, on the deck only. Design and the full
connections diagram: [NETMAP.md](NETMAP.md).

### Maps and positions: ATAK

ATAK-CIV on the A13 shows positions, markers, routes and chat on a map. On the deck:

- **A TAK server** (FreeTAKServer or OpenTAKServer), reachable only on the deck, the tailnet
  and over Reticulum by approved devices.
- **A CoT bridge** beside `rnsd`: it carries ATAK's positions and chat over Reticulum
  (compressed and split to fit its packets), so ATAK works over LoRa through the T-Beam and
  the A13's Heltec, with ATAK itself unchanged. Adapted from Parallel's MIT-licensed
  `cot_bridge.py`.
- **SATI on the map:** SATI posts the deck as a marker and reads where the A13 is, for the
  HUD's globe and HOME / AWAY dots.
- **The deck's own position:** a GNSS module on the ESP32 watchdog (like the NAS's optional
  GNSS module), passed to the computer over the ESP32's serial link. No USB GPS.

To check first: whether the bridge's phone side can share Sideband's Reticulum on the A13.
Fallback: Meshtastic's ATAK plugin (it would mean reflashing the radios). Details:
[ATAK.md](ATAK.md).

**Rules:** at normal power, 915 MHz is licence-free in the US (FCC Part 15). Licence-free
settings only, because amateur bands don't allow encryption.

## Software

| Job | Choice | Notes |
|---|---|---|
| OS | Debian 13 or Ubuntu 24.04, x86-64, light desktop | Encrypted at install |
| SATI | ai-dev-assistant's `docker compose up` | Unchanged; `.env` on the encrypted disk |
| Local models | LM Studio (SATI's offline default) or Ollama, on the host with GPU acceleration | Plus nomic-embed-text for the library |
| Data | Neon online; SQLite offline (SATI's own fallback) | |
| Radio | `rns`, `lxmf`, `rnsd`, SATI's Reticulum service, MeshChat | On the host, beside Docker |
| Hotspot | `hostapd` on the hotspot ALFA, NAT to the client ALFA, a DHCP server (e.g. `dnsmasq`) | On the host |
| Meshtastic | The deck's Meshtastic link (the `meshtastic` Python library) holding the Heltec V4; SATI's Meshtastic side | On the host; the link in this repo, `software/meshlink/` |
| Netmap | A collector service and its app window, every device and link on one screen | This repo, `software/netmap/`; see [NETMAP.md](NETMAP.md) |
| Security | nftables firewall, USBGuard, Suricata, a file-integrity check; the Security Hub service and its view | This repo, `software/security-hub/`; see [SECURITY-HUB.md](SECURITY-HUB.md) |
| Maps | ATAK-CIV on the A13; FreeTAKServer or OpenTAKServer and the CoT bridge on the deck; the deck's position from the ESP32's GNSS | See [ATAK.md](ATAK.md) |
| Watchdog link | A small service between the ESP32 and SATI | This repo, `software/` |
| Backups | `restic`, encrypted, to the travel drive and to the Apache NAS; Btrfs snapshots for undo | This repo, `software/backup/`; see [BACKUP.md](BACKUP.md) |
| Offline extras | Kiwix (offline Wikipedia, manuals), offline map tiles for ATAK | Later |

**For SATI (in its own repo, later):** speech without the internet (SATI's voice uses Google
Speech-to-Text today; whisper.cpp and Piper would cover offline), the Reticulum service
from its REMOTE.md, and CoT: posting the deck as a marker and reading positions for the HUD.

## Phases

1. **The computer on the bench.** Board, memory, NVMe, Wi-Fi, a screen; Linux, Docker and
   SATI running; the firewall and USBGuard before joining any outside network; Btrfs
   snapshots and the first backup to the travel drive; the ALFA
   hotspot with an A16 reaching the HUD over it; LM Studio with a 7-14B model. Measure tokens per second, watts and
   temperatures.
2. **Power and the watchdog.** Battery, the board's own battery, the charging inlet and
   chargers (wall, car, solar), 5 V rail, ESP32 with relay, fans, sensors, GNSS,
   push to talk, light and OLED, the case switches.
3. **Reticulum.** Both RNodes (the deck's T-Beam, the A13's Heltec) flashed and tested;
   `rnsd`, SATI's Reticulum service, MeshChat; the deck bridging; the A13 reaching SATI with
   Wi-Fi and data off.
4. **ATAK.** The TAK server on the deck, ATAK-CIV on the A13 over Wi-Fi first, then the CoT
   bridge over Reticulum and LoRa; the deck's position; SATI on the map.
5. **Netmap, Meshtastic and the Security Hub.** Netmap for Reticulum and the hotspot first (the hotspot part
   can start in phase 1), then Tailscale, SATI and the ESP32; then the Heltec V4 on
   Meshtastic and its nodes, SATI answering the iPhone over Meshtastic, and passing messages
   between the iPhone and the A13. Then the Security Hub beside Netmap.
6. **The case.** Measure the case; CAD for the lower deck, the top panel and the lid screen
   mount; print, assemble, and test heat with the lid open and closed.
7. **Offline extras.** Offline speech in SATI, Kiwix, offline map tiles.

## Security

SATI's keys now travel with the deck (`.env`: Anthropic, Google, Neon), so:

- **Full-disk encryption** (LUKS) with a passphrase at boot. Without it, a lost deck is a
  lost set of keys.
- **Backups** are encrypted and kept off the deck: [BACKUP.md](BACKUP.md).
- **If the deck is lost:** restore onto a new board from the backups, and rotate the Anthropic key, the Google key and the Neon password,
  and revoke its Tailscale node.
- SATI's own rules still hold: its device gate, `docker-guard`, and the terminal and code
  running only on the deck itself.
- The hotspot uses WPA2/WPA3 with a strong passphrase; SATI's device gate still asks every
  phone for its device key. The client ALFA joins outside networks only when wanted. There's
  no Bluetooth.
- Over Reticulum, SATI answers only approved identities, chat only; bridging passes others'
  traffic only as encrypted packets it can't read.
- Over Meshtastic, SATI answers and passes on only direct messages from approved nodes; never
  a shared channel.
- Positions are sensitive: the TAK server is never reachable from the internet, only by
  approved devices on the deck, the tailnet or Reticulum.
- **A firewall from day one:** nothing on the deck answers from an outside network (hotel or
  café Wi-Fi); the hotspot and the tailnet reach only SATI's HUD, Reticulum and the TAK
  server. Unknown USB devices are blocked until allowed.

### Kill switches

Software can be fooled; a wire that isn't connected can't. A row of switches on the top
panel cuts the power to each thing that can see, hear or transmit, so it's gone from the
computer entirely, whatever the software thinks:

| Switch | Cuts | When it's off |
|---|---|---|
| **CAM** | The camera's USB power | No camera exists, to any program |
| **MIC** | The mic's USB power | No microphone exists; push to talk does nothing |
| **LORA** | The T-Beam's and the Meshtastic Heltec V4's USB power | The deck is silent on both LoRa networks |
| **WI-FI OUT** | The client ALFA's USB power | The deck can't join, or be reached from, any outside network |
| **HOTSPOT** | The hotspot ALFA's USB power | The deck's own Wi-Fi is gone |

- **Guarded toggles,** each with a flip-up cover, so a bag or a knee can't switch one by
  accident, and so you can tell by touch which way each one is set.
- **How they cut:** each switch breaks the 5 V power wire in that device's USB cable. With no
  power, the device simply isn't there. No firmware or driver can turn it back on.
- **The deck's T-Beam has no battery of its own,** so cutting its USB really turns it off.
  (A T-Beam can take an 18650 cell; the deck's runs from USB only.)
- **The ESP32 reads where each switch is** through a second set of contacts, only reading,
  never switching. The status OLED, Netmap and the Security Hub show "CAM off (switch)".
- **The Security Hub watches them:** a device showing up while its switch is off is a
  critical alert (something's been rewired), and flipping one while the deck is locked is
  noted.
- **All five off** is a hardware lockdown: no camera, no mic, nothing transmitting. SATI,
  the screen and the keyboard still work, offline.
- The GNSS module only listens, so it has no switch; the ESP32 can turn it off in software
  if wanted.

### The Security Hub

A view beside Netmap that watches everything trying to get in and tells you in plain
words: scans from hotel Wi-Fi, a stranger on the hotspot, someone probing SATI's HUD,
SATI's device gate saying no, unknown Reticulum or Meshtastic identities, failed logins,
unknown USB devices, and the case opened or moved while the deck is locked (magnet switches
and GNSS on the ESP32). Alerts, Investigate (SATI explains, offline too) and Respond: one-off
actions (block, slow down, quicksand, kick off, leave the network, Blitz, lockdown; always
asked first) and protections you switch on that then act by themselves (stop probing, rate
limit, guard the login, strangers wait, quicksand for scanners). **Quicksand** is a tarpit
and honeypot together: an attacker gets slow, fake pages while the deck logs every move.
**Protocol 237** lies behind its fake login: a generated maze of ever-deeper fake levels,
each with another login, different for each attacker and with no way out. **The Shining** is
its last room: after enough time in the maze the deck lets them "win", into a fast, calm Gold
Room where they show what they really wanted; when they reach for it, everything they took
turns out to be tripwires, nothing leaves, and the lights go out.
**Blitz** throws everything at one attacker at once while your own devices keep working;
it never attacks back. Four levels of readiness set how watchful the deck is: **At ease**,
**Parade rest** (outside networks), **Stand To** (early warning: a new network, the deck
locked, small alerts adding up) and **Attention** (a Blitz); it steps back down one level at a
time. High alerts reach your phone
over Reticulum or Meshtastic. Design: [SECURITY-HUB.md](SECURITY-HUB.md).

## Open questions

- **The computer:** the Framework Ryzen AI 9 HX 370 mainboard (recommended, $849, memory confirmed), or
  the LattePanda Sigma?
- **Vents through the case** for running hard with the lid closed, or lid-open only?
- **The keyboard:** the Perixx PERIBOARD-510 H with its touchpad, or a 60% keyboard and the
  touchscreen to point?
- **The screen:** is there a brighter 11.6" touchscreen than about 300 nits?
- **Top panel access:** magnets or thumb screws?
- **Publishing the deck's interfaces:** stay unpublished everywhere, or publish (without a
  location) when parked at a fixed camp, so the local network can find it?

Decided: the deck is SATI's only computer on the road; Apache 2800, custom layered interior
with fans; screen in the lid; keyboard and the deck's T-Beam RNode on the top panel; the A13
a separate node with its own Heltec; ESPHome watchdog; the deck as the Reticulum bridge and
the owner's personal Transport Node (devices connect only to it; discovery on, a
bootstrap-only link to the wider network);
ATAK over Reticulum; no Wi-Fi HaLow (it needs different equipment); the deck's own 5 GHz
hotspot on an ALFA AWUS036ACM, separate from the card that joins outside Wi-Fi; a Heltec V4
on Meshtastic to see the iPhone's radio, the camp node and the NAS, with SATI answering them
and passing messages between Meshtastic and Reticulum; Netmap to show it all; a firewall from
day one and a Security Hub that acts only when you say so, or through protections you've
switched on.
