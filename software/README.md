# Software

The deck's own code, not SATI's (SATI comes from ai-dev-assistant unchanged). Starts in
phase 1 with the setup script: Linux, Docker, the GPU drivers, LM Studio or Ollama, and
SATI's checkout. Then, in phase 2, the small service between the ESP32 and SATI, and in
phase 5 Netmap (`netmap/`, see [../docs/NETMAP.md](../docs/NETMAP.md)).
