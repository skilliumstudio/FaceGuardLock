# Changelog - FaceGuard Lock (Skillium Studio)

## v2.0.0 - Windows x64 Release
- **Single-File Installer (`FaceGuardLock-v2.0-Win64-Setup.exe`) & ZIP Package:** Standalone Windows x64 installer bundling compiled binaries and ONNX models with HMAC-SHA256 integrity checks (`integrity.sha256`), alongside `FaceGuardLock-v2.0-Win64.zip`.
- **Low-End CPU Optimization:** Dynamic ONNX intra-op thread scaling and frame pacing matched to host CPU cores, with 0% CPU usage while unlocked.
- **IR Priority & Virtual Camera Filtering:** Prefers Windows Hello NIR cameras (`L8`/`L16` via `KSCATEGORY_SENSOR_CAMERA`), falls back to physical RGB/USB webcams, and filters virtual cameras in Auto mode.
- **Strict Solo-Owner Mode:** Shoulder-surfing detection with tunable background distance cutoffs (`Strict`, `Balanced`, `Relaxed`).
- **Multiple Face IDs & Auto-Learning:** Add, rename, toggle, and delete ArcFace 512-D profiles, with anchor-guarded sample updates after PIN unlock.
- **Minimal Lock Screen & Status Toggles:** Standard `"Enter password"` tile with configurable Verified Hold (`0s`-`8s`), one-time Emergency Password auto-restore, and per-item Hide/Show visibility controls.
- **Recovery Options:** Temporary native password reveal via Emergency Override Password and hardware-bound Trusted USB Recovery Key.
- **Upcoming Platforms:** Native macOS and Linux packages are planned for future releases.
