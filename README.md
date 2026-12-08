# FPS Sensitivity, Yaw & cm/360° Reference (DACH)

Lightweight mathematical reference for 1:1 mouse sensitivity conversion across competitive FPS engines using exact degrees-per-count (`yaw`) constants and hardware polling benchmarks.

## Live Browser Lab (Free & Local)
- **eDPI & Sensitivity Converter (42 Game Pairs):** https://lagbench.com/edpi-rechner/
- **Maus Polling Rate Checker (125–4000+ Hz):** https://lagbench.com/maus-polling-rate-test/
- **HTML5 Gamepad & Stick-Drift Tester:** https://lagbench.com/gamepad-tester/
- **2026 Pro & Hardware Benchmark Study:** https://lagbench.com/benchmark-2026/

## Core Formula
`cm_per_360 = (360 / (ingame_sens * game_yaw * mouse_dpi)) * 2.54`

| Game | Engine / Yaw Constant |
| :--- | :--- |
| Counter-Strike 2 (CS2) | `0.022` |
| Apex Legends | `0.022` |
| Valorant | `0.07` |
| Fortnite (%) | `0.005555` |
| Overwatch 2 / CoD Warzone | `0.0066` |
| Rainbow Six Siege | `0.005729` |
