# LVLFORCE V2.5 (Factory Lock, Auto Backup & Failsafes)

Test build line **V2.5** (`com.lvlforce.v25`) designed to drop straight onto an existing V2 unit over Bluetooth OTA without losing calibration, while keeping **V2** frozen and ready for the future **V3** dual-hardware build.

## What Is New in V2.5

### 1. 2-Layer Factory Dead-Level Lock + User Calibration
- **Factory layer (`lvl_factory` NVS namespace):** Set once on your dead-level bench after the unit is sealed in its casing. Protected by a lock flag and hidden behind a magic-key command (`CMD_FACTORY_LOCK` = `0x10` + `"LVL2"`). Normal **Clear zero**, **Bluetooth OTA**, and **Wi-Fi OTA** updates **never erase or overwrite** it.
- **User layer (`lvlforce_v2` NVS namespace — preserved from V2!):** Live angle = `(raw − factory zero) − user offset`. Customers can still fine-tune with **Set zero**; tapping **Clear zero** snaps cleanly back to your locked Factory Dead-Level Zero instead of raw chip tilt.
- **Existing V2 migration:** Flashing `LVLFORCE_V2_5.bin` over **Bluetooth OTA** or **Wi-Fi OTA** preserves existing V2 user offsets, mounting map, and caravan dimensions automatically.

### 2. Automatic Phone-Side Calibration Backup & 1-Tap Restore
- The app automatically saves each unit's calibration (`pitchOffset`, `rollOffset`, axis map, jockey & track mm) inside phone storage keyed by unit ID.
- If a unit is ever wiped over USB (e.g., `Erase All Flash`) or replaced, the app alerts you on connect and restores the exact saved calibration via **Settings → Unit → Restore Backup** (`CMD_RESTORE_OFFSETS` `0x12`).

### 3. Hardware & Firmware Failsafes
- **OTA Rollback Safety:** Calls `esp_ota_mark_app_valid_cancel_rollback()` once boot + IMU + BLE succeed, so a bad future firmware auto-rolls back instead of bricking.
- **MPU6050 `WHO_AM_I` (`0x75`) Check + 9-Clock I2C Bus Recovery:** Recovers cleanly if SDA gets stuck low from vibration/brownout, and reports the detected chip ID in **Settings → Live Unit Diagnostics**.
- **Gyro Stillness Auto Re-Lock:** Re-locks resting bias after ~1 s steady even if the unit was moved at boot.
- **App Store Clean Permissions:** Removed unused `NSLocationAlwaysAndWhenInUseUsageDescription` from iOS `Info.plist`.

### 4. Bench Factory Lock Methods
- **In-app (hidden collapsible section):** **Settings (`⚙`) → Unit → Bench Factory Calibration (Locked Zero)** → **Lock Dead-Level Zero** / **Unlock (Bench Only)**.
- **USB Serial Monitor (`115200` baud):**
  - `FACTORY STATUS`
  - `FACTORY LOCK`
  - `FACTORY UNLOCK`

---

## Compatibility With V2
- **BLE UUIDs:** Same V2 family (`20200000`..`20200005-5c1e-4b6a-9c1d-4c564c320000`) so your test unit and existing V2 units work together.
- **App ID:** `com.lvlforce.v25` (installs cleanly side-by-side next to V2).
- **Wi-Fi Service AP:** `LVLFORCE_V2_5` / `level1234` (`http://192.168.4.1`).
- **Arduino IDE:** Board `ESP32C6 Dev Module`, `USB CDC On Boot: Enabled`, Partition **`Minimal SPIFFS (1.9MB APP with OTA)`**, **`Erase All Flash: Disabled`**.

---

## Release Outputs (**Releases → `latest`**)
- `LVLFORCE-V2.5.apk` — Android app (`versionName "V2.5"`)
- `LVLFORCE-V2.5-unsigned.ipa` — iOS app for SideStore (`2.5.0` internally for Apple, displays `V2.5` in-app)
- `LVLFORCE_V2_5.bin` — ESP32-C6 + MPU6050 firmware (`FW_VERSION "V2.5"`)
- `latest.json` — OTA manifest (`firmware.v25`)
