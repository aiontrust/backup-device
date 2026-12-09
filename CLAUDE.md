# backup-device

The cyberdeck that is SATI's mobile home: it runs SATI (`aiontrust/ai-dev-assistant`) in
full and is the only computer the owner travels with. Read `docs/DESIGN.md` for the build
and `docs/INTEGRATION.md` for what lives in which repo.

Rules:
- SATI's own code stays in ai-dev-assistant. If a change would help SATI on any computer, it
  belongs there; only deck-specific things (hardware, case, OS setup, ESP32 firmware, the
  ESP32-to-SATI service, radio configs) belong here.
- Must keep working offline: local models, SQLite and the library with no network.
- No secrets in git: no keys, `.env`, or credentials. No large files either (models,
  `.zim`, map tiles): those are downloaded onto the device by scripts.
- Target: an x86-64 board (the computer is still being chosen; see DESIGN), Debian or
  Ubuntu. SATI runs in Docker as its README says; the deck's own services (the ESP32 link,
  `rnsd`, the Meshtastic link, SATI's Reticulum service) run on the host under systemd.
- The ESP32 firmware is ESPHome, in `firmware/companion/`.
- Radio is Reticulum (`rns`, `lxmf`): SATI's network. `rnsd` holds the T-Beam; other programs
  connect to it. Over LoRa: chat and status only. The deck is the owner's personal Transport
  Node: their devices connect only to it, and it reaches the wider network through
  discovery and a bootstrap-only link, never by pointing devices at public gateways.
  A separate Heltec V4 runs Meshtastic for the Meshtastic devices (the iPhone's radio, the
  camp node, the NAS): the deck's Meshtastic link holds it, and SATI answers approved nodes
  by direct message and passes messages between the two networks. Never bridge shared
  channels.
- The case layout is custom. Only parts are shared with `aiontrust/apache-nas`, never its
  layout. Never change the apache-nas repo from here.
- There is no other home computer: the deck is the home base. Don't plan around a laptop or
  home PC.
- Write docs in plain language for the owner, like SATI's docs.
- Commit or push only when asked; work on a branch, not `main`.
