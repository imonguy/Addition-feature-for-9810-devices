# Addition feature for un1ca 9810

> **WARNING:** Your device may face serious risks. I take no responsibility for Knox trip, bricking, bootloops, data loss, or any device/hardware damage caused by using this module.

All-in-one root module for **Exynos 9810** (`crownlte`, `star2lte`, `starlte`) running **UN1CA 9810 Unofficial** across KernelSU next.

## Key Features
- **Persistent Power Saving Lock:** Disables auto-off rules (`low_power_auto_off=0`, `adaptive_power_saving=0`) and restores Power Saving Mode when `/data/adb/un1ca_9810_psm_lock` is set to `1`, preventing Device Care (`lool`) from silently dropping it.
- **Thermal & Frequency Cap:** Monitors `sem_low_heat_mode` and wake state on an `8s` loop to cap Mongoose M3 (`policy4`) at **3.2 GHz max** in Standard mode and **~2.0 GHz** in Light mode without overvolting or forcing frequencies past kernel/DVFS limits.
- **Safe `floating_feature.xml` Bind-Mount:** Uses `umount -l` cleanup, staging under `/data/adb/un1ca_9810_ff_work.xml`, and SELinux context restoration.
- **AI Feature Groups (Cloud-first):**
  - Galaxy AI / AI Core / Language Core (`offline_llm_enabled=0`, `llm_version=1.70`, `ai_version=20263`)
  - Semantic Search Core 510 + Smart Suggestions + Bixby Finder
  - Now Brief / Now Nudge / Personalized Data Core / AI Brief for UT
  - Weather Wallpaper V7 + MMFW Target Tracking (My FanCam) + GPU Media Context Analyzer + Audio Eraser & Real-time Audio Eraser
- **Stability Fixes:** Disables legacy `smemo` and `snotebook` packages to avoid crashes and runs `pm clear com.samsung.android.lool` only once on initial setup.

## UI Verification Status
- **Verified from feature screenshots:** Weather Wallpaper, Audio Eraser, Target Tracking, Now Nudge (including sub-pages), and Finder/Semantic Search filters (calls, recordings, time ranges, *Máy ghi âm* / *Tiêu đề*, and search bar mic).
- **Pending verification:** Root manager module card screenshot confirming `v2.5.5-stable`, `description`, and `updateJson` status.

## Installation Steps
1. **Download & verify:** Obtain `UN1CA_9810_v2.5.5_Stable_Addition_AI_Features.zip` and verify its SHA-256 checksum matches the release manifest.
2. **Flash in root manager:** Open KernelSU, APatch, or Magisk, go to **Modules**, select **Install from storage**, and flash the ZIP.
3. **Review installer output:** Confirm English console lines (`Verified Exynos 9810 device`, `Power Save lock enabled`, `Installation complete`).
4. **Reboot:** Restart the device so `post-fs-data.sh` bind-mounts `floating_feature.xml` and `service.sh` applies AI, PSM lock, and thermal rules.
5. **Confirm post-boot state:** Verify `versionCode=255`, bind-mount status, and Power Saving Mode lock behavior.

## Quick Commands (Termux / ADB Root)
```sh
su -c 'sh /data/adb/modules/un1ca_9810_4_features_hotfix/un1ca_9810_addition_feature.sh status'
su -c 'sh /data/adb/modules/un1ca_9810_4_features_hotfix/un1ca_9810_addition_feature.sh light'
su -c 'sh /data/adb/modules/un1ca_9810_4_features_hotfix/un1ca_9810_addition_feature.sh std'
