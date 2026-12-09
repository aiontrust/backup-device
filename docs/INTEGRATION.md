# SATI on the deck

The deck runs SATI itself, from [aiontrust/ai-dev-assistant](https://github.com/aiontrust/ai-dev-assistant),
unchanged. There's no second assistant and nothing to sync: SATI's conversations, memories
and library live where SATI keeps them (Neon online, SQLite offline), as on any computer it
runs on.

(This page replaces the earlier plan, in which the deck was a separate backup that synced
with SATI on another computer.)

## Who owns what

| | Lives in | What |
|---|---|---|
| SATI | ai-dev-assistant | The backend, the HUD, Docker setup, models, memory, the library, voice, tools; its Reticulum service (planned in its REMOTE.md); its Meshtastic side |
| The deck | this repo | The hardware and case; the OS setup script; the ESP32 firmware; the small service between the ESP32 and SATI; radio configs; anything only the deck needs |

Rule: if a change would help SATI on any computer, it goes in ai-dev-assistant. If only the
deck needs it, it goes here.

## Running SATI on the deck

- Clone ai-dev-assistant on the deck and run `docker compose up --build`, as its README says.
  The HUD is at `http://localhost:3000`.
- `.env` (Anthropic key, Neon, the Google key file) lives on the encrypted disk, never in
  either repo.
- **Offline:** SATI falls back to SQLite when Neon can't be reached, and to LM Studio or
  Ollama when Claude can't. Both run on the deck's host with GPU acceleration; SATI reaches
  them at their usual ports.
- **Linux, not Windows:** SATI's REMOTE.md runs its Reticulum service outside Docker because
  Docker Desktop on Windows can't reach USB radios or multicast. On the deck's Linux that
  limit is gone; the service still runs on the host beside `rnsd`, which already holds the
  T-Beam.

## The ESP32 and SATI

A small service in this repo (`software/`) sits between the ESP32 (USB serial) and SATI
(its API on `localhost`, which SATI's device gate treats as local):

- **Push to talk:** the button's `btn ptt down` / `up` start and stop SATI's dictation, as
  the HUD's own push to talk does.
- **Status light and OLED:** show SATI's state (listening, thinking, speaking, offline,
  which model is active) and the battery.
- **Heat:** when the ESP32 reports the lower deck getting hot, ask SATI to unload the local
  model, or switch to Claude if online.
- **Shutdown:** when the ESP32 reports low battery, stop SATI's containers and shut down
  cleanly.

Which SATI endpoints these use is decided when the service is written; anything SATI lacks
for it (e.g. a way to start dictation from outside the HUD) is added in ai-dev-assistant.

## What SATI needs that it doesn't have yet

Tracked here, built in ai-dev-assistant:

1. **Offline speech.** SATI transcribes with Google Speech-to-Text, which needs the
   internet. On the road it also needs whisper.cpp (listening) and Piper (speaking) as
   fallbacks.
2. **The Reticulum service** from its REMOTE.md: its own identity, an approved list, replies
   from the active model.
3. **CoT for ATAK:** post the deck as a marker with its status, and read the A13's position
   from the TAK server on the deck, for the HUD's globe and HOME / AWAY dots (see
   [ATAK.md](ATAK.md)).
4. **Meshtastic:** answer approved Meshtastic nodes (the iPhone's radio) by direct message,
   and pass messages between Meshtastic and Reticulum ("to A13: …"), through the deck's
   Meshtastic link. See DESIGN, "SATI on Meshtastic".
5. **Security events for the deck's Security Hub:** write device-gate refusals, requests
   from unknown Reticulum and Meshtastic identities, and the HUD's web errors where the Hub
   can read them; explain an alert when asked; send high and critical alerts to the owner's
   phone over Reticulum or Meshtastic. Never act on an alert without the owner's OK. See
   [SECURITY-HUB.md](SECURITY-HUB.md).
6. **Being told about the hardware:** battery, temperature and the radio's state, for the
   HUD (its SIGNAL light) and for SATI to mention when asked.
