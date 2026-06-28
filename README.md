# FördeRacer Basestation OTA Firmware Repo

This folder shows what your **public GitHub repo** needs to contain for the OTA self-update system.

## Files in the GitHub repo

| File                | Description                                        |
| ------------------- | -------------------------------------------------- |
| `version.json`    | Version manifest – the basestation polls this URL |
| `basestation.bin` | The compiled firmware binary                       |

## How it works

1. After boot the basestation waits 30 s, then fetches `version.json` from GitHub
2. It compares `"version"` against the value compiled in with `-D BS_FW_VERSION`
3. If they differ the **"↑ Update verfügbar"** button lights up in the UI
4. The user clicks it, confirms, and the ESP32 streams `basestation.bin` directly into its own flash via the ESP-IDF `Update` API
5. After a successful flash it reboots; the UI auto-reloads after 8 s

## Releasing a new version

1. Build the firmware in PlatformIO:`pio run -e basestation`Output: `basestation/.pio/build/basestation/firmware.bin`
2. Copy/rename it to `basestation.bin` in **this** GitHub repo
3. Update `version.json`:

   ```json
   {
     "version": "1.1.0",
     "url": "https://raw.githubusercontent.com/YOUR_USER/YOUR_REPO/main/basestation.bin",
     "notes": "What changed"
   }
   ```
4. Also bump `-D BS_FW_VERSION='"1.1.0"'` in `basestation/platformio.ini` for the **next** build(Otherwise the new firmware would immediately report a pending update to itself)
5. Push both files to GitHub – deployed basestations will pick up the update within 30 minutes

## Configuration in platformio.ini

```ini
-D BS_FW_VERSION='"1.0.0"'
-D BS_OTA_CHECK_URL='"https://raw.githubusercontent.com/YOUR_USER/YOUR_REPO/main/version.json"'
```

Replace `YOUR_USER/YOUR_REPO` with your actual GitHub username and repository name.

## Security note

The firmware download uses `WiFiClientSecure` with `setInsecure()` (certificate not verified).
This is acceptable for a hobby project on a trusted local network.
For a production setup you should pin the GitHub/DigiCert root CA certificate.
