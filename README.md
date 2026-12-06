# Unisoc-GSI-VoLTE-Fix
Systemless VoLTE, ViLTE &amp; Airplane-mode IMS auto re-registration fix for Unisoc devices running AOSP GSI ROMs (Android 14–17).
# UniSoc GSI IMS Fix (VoLTE • ViLTE • Auto Re-Registration)

Systemless root module (**APatch / Magisk / KernelSU**) designed to restore native **VoLTE**, **Video Calling (ViLTE)**, and **UT services** on **UniSoc / Spreadtrum** devices running AOSP GSI ROMs (Android 14–17).

---

## Key Features
- **Native VoLTE & ViLTE Support:** Forces IMS voice and video capabilities across AOSP-based GSI builds (tested on PixelOS, Infinity X, etc.).
- **Airplane Mode Auto Re-Registration Fix:** Patches `ImsServiceImpl` so VoLTE automatically re-registers after toggling Airplane Mode ON/OFF without needing a reboot.
- **Persistent IMS Bridge:** Keeps the Spreadtrum RIL-IMS bridge active and overrides carrier/framework IMS capability checks.
- **Systemless & Safe:** Works cleanly via APatch, Magisk, and KernelSU without modifying `/system` directly.

---

## Technical Changelog (Under the Hood)
1. **Smali Patch (`com.spreadtrum.ims.ImsServiceImpl`):**
   - Forced `volteEnable (p1)` and `wifiEnable (p2)` parameters to `true` (`0x1`) at the entry of `updateImsFeatures(ZZ)V` to prevent `EVENT_GET_RAT_CAP_RESULT` from disabling IMS features after radio state resets.
   - Injected `invoke-virtual {p0}, Lcom/spreadtrum/ims/ImsServiceImpl;->turnOnIms()V` inside feature-enable branches to guarantee RIL IMS registration triggers immediately.
2. **System Properties (`system.prop`):**
   - Enabled `persist.dbg.volte_avail_ovr=1`, `persist.dbg.vt_avail_ovr=1`, `persist.dbg.wfc_avail_ovr=1`, and `persist.sys.ims.vt_resolution=1`.
   - Configured modem stability flags (`vendor.ril.modem.assert=0`, `persist.vendor.sys.modemreset=1`) and single-stack IMS bridge (`persist.vendor.sys.single.imsstack=true`) to prevent baseband drops on Airplane Mode toggles.

---

## Compatibility
- **SoCs:** UniSoc / Spreadtrum platforms using `com.spreadtrum.ims` (e.g., T606, T612, T616, T618, etc.)
- **ROMs:** AOSP-based GSI ROMs (Android 14, 15, 16, 17). *(Note: Not intended for OneUI/OEM port ROMs that rely on `com.sec.imsservice`).*
- **Root Solutions:** APatch, Magisk, KernelSU

---

## Installation
1. Download the latest flashable `.zip` from the [**Releases**](../../releases) page.
2. Open **APatch / Magisk / KernelSU** $\rightarrow$ go to **Modules** $\rightarrow$ **Install from storage**.
3. Select the downloaded `.zip` file and **Reboot** your device.

### Dual-SIM Note (Airtel + Jio)
If VoLTE drops on a secondary SIM (e.g., Airtel) while mobile data is active on another SIM, manually ensure an **`ims` APN** (`Name: ims`, `APN: ims`, `APN type: ims`) exists under that SIM's Access Point Names in Settings.

---

### Credits & Developer
- **Author:** Deep (Black-Shadow)
- **Ported / Based on:** [Bocchi-The-Dev/X6525-ims](https://github.com/Bocchi-The-Dev/X6525-ims)
