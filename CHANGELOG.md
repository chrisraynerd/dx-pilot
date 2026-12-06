# DX Pilot release history

## 0.5.7 — 6 December 2026

- Fix on-device keyboard input being discarded during routine firmware checks.
- Defer automatic downloads and new secure-feed connections during text entry;
  existing cluster and PSK sessions continue polling.
- Prevent page-advance commands from dismissing Settings and add local support
  diagnostics for Settings exits, without recording typed text or passwords.
- Preserve station/Wi-Fi settings, touch calibration, imported log and orientation.
- Matching functionality for all four supported display profiles.

The reported unexpected return from the keyboard to home has not been reproduced;
this release fixes the confirmed dropped-input cause and adds diagnostic evidence
if the separate exit recurs. Hardware integration checks cover the 2.8-inch model;
the other profiles share the fix and have build/package validation.

## 0.5.0 — 21 October 2026

- Matching firmware for the 2.8-inch CYD and 3.5-inch ESP32-3248S035C.
- HF propagation reports and maps, DX spots, shack clock and weather.
- Personal ADIF/LoTW DXCC tracking, independent rarity alerts and custom clusters.
- On-device and local web settings, Wi-Fi updates and optional device counting.
- Both builds installed and checked on real hardware, with saved settings preserved.

Website and installer: [www.dxpilot.co.uk](https://www.dxpilot.co.uk/).
