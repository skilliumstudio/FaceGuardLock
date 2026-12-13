# Changelog - FaceGuard Lock (Skillium Studio)

## v2.0.4 - Windows x64 Release
- **Release Update (`FaceGuardLock-v2.0.4-Win64-Setup.exe` & `FaceGuardLock-v2.0.4-Win64.zip`):** Updated Windows x64 installer and archive build with automated version sync and verified package integrity.

## v2.0.0 - Windows x64 Release
- **Single-File Installer (`FaceGuardLock-v2.0-Win64-Setup.exe`) & ZIP Option:** Standalone Windows x64 installer with built-in package verification, alongside the optional `FaceGuardLock-v2.0-Win64.zip` archive.
- **Low-End CPU Optimization:** Adaptive threading and frame pacing matched to processor core count, plus 0% CPU usage while unlocked.
- **IR Priority & Virtual Camera Filtering:** Prefers Windows Hello Infrared (IR) cameras when available, falls back to physical RGB/USB webcams, and filters out virtual webcams in Auto mode.
- **Strict Solo-Owner Mode:** Shoulder-surfing detection with tunable background distance presets (`Strict`, `Balanced`, `Relaxed`).
- **Multiple Face IDs & Auto-Learning:** Add, rename, toggle, and delete multiple named profiles, with drift-guarded adaptive updates after verified unlock.
- **Minimal Lock Screen & Stealth Toggles:** Clean `"Enter password"` sign-in tile with configurable Verified Hold (`0s`-`8s`), one-time Emergency Password auto-restore, and per-item Hide/Show status controls.
- **Dual Emergency Recovery:** Temporary native Windows password reveal via Emergency Override Password plus hardware-bound Trusted USB Recovery Key.
- **Upcoming Platforms:** Native macOS and Linux installers are planned for future releases.
