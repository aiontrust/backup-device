# Parts list

Rough prices in USD, December 2026; check before buying (memory prices especially move).
The phases are in [../docs/DESIGN.md](../docs/DESIGN.md#phases).

## The computer (phase 1)

For the recommended Framework Laptop 13 mainboard. The board's price is from Framework's
page; check the rest there before buying. The LattePanda Sigma alternative needs its
own list (memory is built in; 19-20 V power).

| Part | Example | Price |
|---|---|---|
| Mainboard | Framework Laptop 13, AMD Ryzen AI 9 HX 370 (Radeon 890M) | $849 (Framework, December 2026; was $999) |
| Its cooling | Framework's fan and heatsink for that board | To check |
| Memory, 64 GB | 2 × 32 GB DDR5-5600 SO-DIMM (the board has 2 sockets, up to 96 GB). Always two sticks: the graphics share the memory, and two sticks give twice the speed, which local models need | $1,050 from Framework (December 2026); compare elsewhere |
| NVMe SSD, 2 TB | M.2 2280, PCIe 4.0 (e.g. SanDisk SN7100) | $505 from Framework (December 2026); compare elsewhere |
| Hotspot adapter | ALFA AWUS036ACM (MediaTek MT7612U), dual-band AC1200, USB 3.0, 2 × 5 dBi antennas; the deck's own Wi-Fi (see DESIGN, "Wi-Fi") | $59.40 (Amazon, December 2026) |
| Expansion cards | Framework's cards for the board's USB-C slots: three USB-C (screen, power, the USB 3 hub) and one USB-A (the hotspot ALFA); an Ethernet card to plug into the edge USB-C port when needed | USB-C $10, USB-A $10, HDMI $22, DisplayPort $19, Ethernet (2.5 Gbit, RTL8156) $39, microSD $19, SD $25 (Framework, December 2026) |
| Short USB cable and 2 RP-SMA extension cables | To put the ALFA under the top panel and its antennas on top | $10-20 |
| Second ALFA AWUS036ACM | For joining outside Wi-Fi, behind the WI-FI OUT kill switch; the board's M.2 Wi-Fi slot stays empty | $59.40 (Amazon, December 2026) |
| Webcam | Small bare USB (UVC) camera board, 1080p, for the lid above the screen | To check |
| Kill switches, 5 | Guarded toggle switches with flip-up covers, two-pole (one pole cuts USB 5 V, the other tells the ESP32), rated 2 A or more | $15-30 |
| USB cables to cut into | Short ones for each switched device, so the 5 V wire can run through its switch | $10-15 |
| Screen, 11.6", in the lid | Touchscreen portable monitor on one USB-C cable (video, power and touch), e.g. Wimaxit M1161CT V2 (listed 274.3 × 172.7 × 7.6 mm); check it's 1920 × 1080 | $80-150 (to check) |
| Thin flexible USB-C cable | For the run across the lid's hinge; rated for video (DisplayPort alt mode) | $15-25 |
| Keyboard with touchpad | Perixx PERIBOARD-510 H: wired USB, scissor keys, 230 × 160 × 17-20 mm | $44.99 (Perixx, December 2026) |
| USB 3 hub, 4 ports | Compact, with a separate 5 V power input (from the rail) | $15-30 |
| USB 2 hub, 7 ports | Compact, with a separate 5 V power input, for the radios, keyboard and audio | $15-25 |
| Edge ports | Panel-mount USB-C and USB-A extension cables, for the top panel's edge | $10-20 |
| Data-only USB cable | For the ESP32 (its 5 V wire cut, since the rail powers it) | $5 |
| USB microphone | Small, for the top panel | $10-20 |
| Speaker | Small USB-powered, in the lower deck | $10-15 |
| USB stick, 16 GB+ | For installing Linux | $8 |

## Phones (phase 1)

| Part | Example | Price |
|---|---|---|
| Galaxy A16 5G, one or several | Straight Talk, used on Wi-Fi only with no service; keep the receipt | $39.88 each |

## Power (phase 2)

See [../docs/DESIGN.md](../docs/DESIGN.md#power).

| Part | Example | Price |
|---|---|---|
| USB-C PD power bank, under 100 Wh | Two USB-C outputs, one of 100 W; ideally a low-current ("always on") mode for the watchdog | $80-150 |
| Second bank (optional) | For a long day away from power, or charging in the sun while the first runs the deck | $80-150 |
| Board battery (the buffer, decided) | Framework's Laptop 13 battery, on the mainboard's battery connector, so a bank swap or a power blip doesn't shut the deck off; check it works outside a laptop | To check |
| Wall charger | Two-port GaN USB-C, 140 W or more (one port 100 W to the deck) | $60-100 |
| Car charger | 100 W USB-C PD, for the 12 V socket | $20-40 |
| Folding solar panel | About 100 W, with a USB-C PD output | $150-250 |
| Charging inlet | Panel-mount USB-C socket with a sealed cap, for the case wall, wired to the bank's input | $10-20 |
| USB charging ports | A two-port USB socket on the top panel, from the 5 V rail, for the phones and the A13's Heltec | $5-10 |
| USB-C PD trigger cable, fixed 12 V | From the bank's second port to the 5 V converter | $10-15 |
| Inline fuse holder and fuse | On the 12 V side | $5 |
| 5 V converter | DFRobot DFR1202 (6-24 V in, 5 V, 16 A max), as in the NAS | $15-20 |
| Wire, connectors, short USB cables | | $25 |

## The ESP32 watchdog and companion (phase 2)

The same board, relay and sensor as the Apache NAS watchdog, so spares are shared.

| Part | Example | Price |
|---|---|---|
| ESP32 dev board | ESP32-DevKitC-32UE, on a protoboard | $10-15 |
| 5 V relay module | One channel; across the computer's power-button contacts | $5 |
| Temperature and humidity | AHT20, I2C 0x38 | $5-8 |
| Battery gauge | INA219 or INA226 breakout, same I2C bus | $5-10 |
| GNSS module | UART, with a ceramic patch antenna (u-blox M8/M10 class, Quectel L76K or ATGM336H), wired to the ESP32 | $10-25 |
| OLED, 0.96" I2C | SSD1306, on the top panel | $5-8 |
| NeoPixel | One Adafruit NeoPixel (WS2812B), on the top panel | $2-5 |
| Push-to-talk button | On the top panel | $3 |
| Case fans, 2 | 60-80 mm, 4-pin PWM, 5 V (or 12 V from the trigger) | $20-30 |
| Magnet (reed) switches, 2 | For the Security Hub: lid and top panel opened | $5 |
| Protoboard, headers, jumper wire | | $10 |

## Reticulum radios (phase 3)

| Part | Example | Price |
|---|---|---|
| Full RNode: LilyGO T-Beam, 915 MHz | v1.1 (what the unsigned.io guide uses) or T-Beam Supreme | $35-50 |
| 18650 cell for the T-Beam | Not for the deck: its T-Beam runs from USB only, so the LORA kill switch really turns it off. Only if the T-Beam is ever used on its own | $8-12 |
| Adafruit NeoPixel for the T-Beam | Status light | $2-5 |
| Small OLED for the T-Beam | 0.96" SSD1306, I2C (the guide's wiring: SCL to pin 22, SDA to pin 21, RST to pin 13) | $5-8 |
| Tactical-style 915 MHz antenna | With the right connector for the board (SMA or IPEX pigtail) | $15-30 |
| T-Beam case | Printed, from a published T-Beam RNode design, fitted to the top panel | $10-30 |
| Second node: Heltec LoRa32 V3, 915 MHz | Bare, reflashed from Meshtastic to RNode; the A13's own node, kept with the phone | $20-30 |
| Antenna for the Heltec | 915 MHz, better than the stock one | $10-20 |
| Small case for the Heltec | Printed or bought, to carry it with the phone | $5-15 |
| Battery for the Heltec | LiPo with the board's JST connector, so it runs beside the phone | $8-12 |

Never power either board's radio on without its antenna attached: it can damage the
radio chip.

## Meshtastic radio (phase 5)

So the deck can see the Meshtastic devices (the iPhone's radio, the camp node, the Apache
NAS) and SATI can answer them and pass messages to and from Reticulum. See [../docs/NETMAP.md](../docs/NETMAP.md).

| Part | Example | Price |
|---|---|---|
| Heltec LoRa32 V4, 915 MHz | Like the NAS's, flashed with Meshtastic, USB to the deck, on the top panel | $20-35 (price to confirm) |
| 915 MHz antenna for it | On a fold-flat mount, as far from the T-Beam's as the panel allows | $10-20 |
| Small printed case or bracket | To hold it under the top panel | $5 |

## The case (phase 6)

| Part | Example | Price |
|---|---|---|
| Apache 2800 case | Harbor Freight | $40-50 |
| Printed parts | Lower deck mounts, fan ducts, the removable top panel, the lid screen mount, the lid stay, the cable garage and its flush flap, the camera strip with its shutter, the
kill switch bracket; ASA or PETG | $30-50 |
| Magnets or thumb screws | For lifting the top panel out | $10 |
| M3 heat-set inserts, screws, standoffs | | $15 |
| Cable tidying | Braided sleeve for the hinge, printed cable channels and clips, heat-shrink cable labels | $15-25 |

## Rough totals (without the mainboard and its cooling)

- Memory, storage, screen, keyboard, both ALFAs, the kill switches and the rest of phase 1:
  about $1,850-2,100 plus the webcam, at Framework's December 2026 memory and storage prices (64 GB is $1,050,
  2 TB is $505). Memory is the biggest cost now, more than the board.
- Phones: $39.88 each.
- Power and charging: about $380-635 plus the board battery, and a second bank if wanted.

## Backups (phase 1)

See [../docs/BACKUP.md](../docs/BACKUP.md).

| Part | Example | Price |
|---|---|---|
| Travel drive | Small USB-C SSD, 1-2 TB, carried apart from the deck | To check (storage prices rose in 2026) |
| Spare SSD for the restore test | M.2 2280, so a full restore can be booted and checked | To check |
| Cloud storage (optional) | An encrypted copy when there's internet | Monthly, by size |
- Watchdog, companion and fans: about $70-100.
- Radios: about $105-200, plus about $35-60 for the Meshtastic Heltec V4.
- Case: about $110-150.

Already own the Heltec V3 or the T-Beam? Take them off.

## Notes

- **915 MHz** for every radio part in the US; 868 MHz boards are for Europe.
- **The bank's 12 V:** most 60 W+ banks offer 5/9/12/15/20 V over USB-C PD; the trigger cable
  has to ask for 12 V specifically.

**Framework's December 2026 memory and storage prices**, from its configurator, for
comparing:

| Memory (DDR5-5600) | Price | | Storage (PCIe 4.0 M.2 2280) | Price |
|---|---|---|---|---|
| 32 GB (2 × 16 GB) | $530 | | SanDisk SN7100 1 TB | $235 |
| 64 GB (2 × 32 GB) | $1,050 | | SanDisk SN7100 2 TB | $505 |
| 96 GB (2 × 48 GB) | $2,000 | | SanDisk SN7100 4 TB | $875 |
