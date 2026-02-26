# AGENTS.md

## Cursor Cloud specific instructions

### Repository Overview

This is an ESP32 M5Stack Core OTA (Over-The-Air) firmware binary hosting repository. It contains a pre-compiled firmware binary (`OTA_https.ino.m5stack_core_esp32.bin`) — there is no source code, build system, dependency manifests, linter config, or test framework.

### Key Files

- `OTA_https.ino.m5stack_core_esp32.bin` — Compiled Arduino firmware binary (~1.1 MB) for M5Stack Core ESP32
- `readme.md` — Placeholder README
- `.vscode-upload.json` — VS Code SFTP upload config (fields are empty)

### Running the Application

The core functionality is serving the firmware binary over HTTP(S) for ESP32 devices to download OTA updates. Use Python's built-in HTTP server:

```
python3 -m http.server 8080
```

This serves the repository root at `http://localhost:8080/`, making the firmware binary downloadable at `http://localhost:8080/OTA_https.ino.m5stack_core_esp32.bin`.

### Important Notes

- There are **no dependencies** to install — no `package.json`, `requirements.txt`, or similar files.
- There is **no build step** — the firmware binary is pre-compiled.
- There are **no lint checks or automated tests** in this repository.
- To verify the firmware binary integrity, compare MD5 checksums: `md5sum OTA_https.ino.m5stack_core_esp32.bin`
- The `.ino` in the filename indicates the source was an Arduino sketch, but the source code is not included in this repo.
