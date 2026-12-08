# Maps and positions: ATAK

ATAK (Android Team Awareness Kit) adds what text messages can't: where everyone and
everything is. The free civilian version, **ATAK-CIV**, comes from tak.gov and runs on the
A13. It shows positions, markers, routes and chat on a map, shared as Cursor on Target (CoT)
messages.

This page is the deck's side. SATI's REMOTE.md ("Maps and positions: ATAK") is the source;
here it's fitted to the deck being SATI's home.

## The pieces

```
A13: ATAK-CIV ─▶ CoT bridge (A13 side) ─▶ Sideband's Reticulum ─▶ Heltec ── LoRa ──┐
                                                                                   │
              Wi-Fi or Tailscale (when there's a network) ─────────────────────────┤
                                                                                   ▼
deck: rnsd ◀── T-Beam on USB                                         CoT bridge (deck side)
        │                                                                          │
        └──────────── TAK server on the deck ◀─────────────────────────────────────┘
                              │
                        SATI's backend: posts the deck as a marker, reads positions
```

- **A TAK server on the deck:** FreeTAKServer (Python, like SATI) or OpenTAKServer. It runs
  on the deck, so positions never leave it except to approved devices.
- **SATI on the map:** SATI's backend speaks CoT (small XML messages over TCP or UDP) to that
  server. It posts the deck as a marker with its status, and reads where the A13 is. Those
  positions feed the HUD's globe and its HOME / AWAY dots. That code belongs in SATI's
  repo.
- **ATAK over Reticulum, a bridge, not a plugin:** ATAK itself isn't changed. ATAK sends its
  positions to multicast `239.2.3.1:6969` and chat to `224.10.10.1:17012` on the local
  network. A small Python bridge on each side picks that up, compresses it (zlib), splits
  anything over 400 bytes to fit Reticulum's 500-byte packets, sends it over an encrypted
  Reticulum link, and puts it back together on the other side. One side starts and prints
  its address hash; the other starts with that hash.
  - The script is published under the MIT licence: `integrations/atak/cot_bridge.py` in
    Parallel's Haven repository (github.com/buildwithparallel/haven-manet-ip-mesh-radio).
    Adapt it here with credit.
  - **On the deck,** the bridge runs on the host beside `rnsd` (multicast is simplest outside
    Docker) and hands what it relays to the TAK server, so SATI sees every position and
    chat.
  - **On the A13,** the other side of the bridge needs Python on the phone (Termux) and
    access to Reticulum there. Sideband already holds the Heltec over Bluetooth, and only one
    program can hold a radio, so the bridge has to share Sideband's Reticulum instance.
    **To check first:** whether Sideband shares its instance with other programs on
    Android. If not, the phone side needs another way in.

## Over LoRa

Small and slow, but it fits: a position beacon (about 300 bytes) fits one packet, a chat
message takes two. Send positions every few seconds at most; LoRa carries roughly
1-20 kbit/s and SATI's messages share it.

## The deck's own position

A GNSS module wired to the ESP32 watchdog (like the optional GNSS module in the Apache NAS
plan), not a USB GPS. ESPHome's `gps` component reads it and the ESP32 passes the position
and time to the computer over its existing serial link (`gps ...`, `time ...` lines). The
small service on the deck hands the position to SATI, which posts the deck's marker to the
TAK server. It needs sky view, so a fix comes with the lid open; closed, the last fix is
kept. See DESIGN, "The ESP32 watchdog and companion".

## Other ways over LoRa

- **Meshtastic's official ATAK plugin:** the most mature today, but Meshtastic, not
  Reticulum. It runs on the same T-Beam and Heltec boards, so it's a fallback that would
  need the radios reflashed.
- **Reticulum Telemetry Hub** (FreeTAKTeam, Python): carries TAK traffic with Reticulum; a
  direct bridge to Reticulum's messaging is on its roadmap.
- **RTAK:** a 2024 Florida Atlantic University research plugin for Reticulum over LoRa.
  Current state unconfirmed.

Start with the bridge: it was shown working, and it's Python. Keep the Meshtastic plugin as
the fallback.

## Privacy

Positions are sensitive. The TAK server listens only on the deck itself, the tailnet, and
over Reticulum to approved identities; never on the internet. Only approved devices join.
