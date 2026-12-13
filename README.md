<div align="center">

# FaceGuard Lock
**by Skillium Studio**

### Offline Face Recognition Lock Screen, Anti-Spoofing, and Shoulder-Surfing Protection for Windows

[Key Capabilities](#key-capabilities) | [Screenshots](#ui-screenshots) | [Installation](#quick-start-installation) | [User Guide](docs/USER_GUIDE.md) | [Security](SECURITY.md) | [FAQ](#frequently-asked-questions)

</div>

---

> Works with built-in laptop webcams, USB cameras, and Windows Hello Infrared (IR) sensors. Runs completely offline with 0% CPU usage while unlocked.

<p align="center">
  <img src="assets/architecture-flow.png" alt="FaceGuard Lock Verification Pipeline - Skillium Studio" width="880"/>
</p>

---

## Comparison

Windows Hello rejects standard RGB webcams and does not block bystanders or phone photos on non-IR hardware. FaceGuard Lock pairs local neural face recognition with liveness verification and your PIN without network access or cloud storage.

| Feature | FaceGuard Lock | Stock Windows Hello | Basic Webcam Tools |
| :--- | :---: | :---: | :---: |
| Standard RGB / USB Webcams | Yes | No (IR required) | Yes |
| Hardware IR Sensor Priority | Yes | Yes | Rare |
| Anti-Spoof Liveness Check | Yes (`MiniFASNetV2` / IR) | Hardware IR only | Often vulnerable |
| Shoulder-Surfing Solo-Owner Mode | Yes (distance cutoff) | No | No |
| 0% Idle CPU While Unlocked | Yes (auto CPU scaling) | Yes | Often heavy |
| Multiple Named Face IDs | Yes | Limited | Basic |
| Intruder Photo Capture & Log | Yes (JPEG + JSONL) | No | Rare |
| Hardware-Bound USB Recovery Key | Yes (HMAC-SHA256) | No | No |
| One-Time Emergency Password Reveal | Yes | No | No |

---

## Key Capabilities

### 1. Anti-Spoofing & 512-D Identity Verification
- **Multi-Stage Recognition:** Uses YuNet 5-point landmarks, Umeyama 2D alignment, and ArcFace ResNet-50 (512-dimensional embeddings).
- **Hardware IR Priority + RGB Liveness:** Prefers near-infrared sensors natively when available (immune to screen/print replays). On standard RGB cameras, `MiniFASNetV2` liveness checks run alongside every face match.
- **Verified Hold & Auto-Learning:** Configure live-only (`0s`) or held (`2s-8s`) verification while typing your PIN. Optional anchor-guarded auto-learning records lighting and appearance variations after authenticated PIN unlocks with no runtime overhead during scanning.

### 2. Strict Solo-Owner Mode
- **Multi-Face Allowed:** Other people can appear in frame as long as an enabled Face ID matches.
- **Strict Solo-Owner:** Rejects unlock when another nearby person is detected (`MULTI_FACE_BLOCKED`), with configurable background cutoffs (`Strict 7%/22%`, `Balanced 11%/28%`, `Relaxed 15%/36%`) to ignore distant bystanders.

### 3. Multiple Named Face IDs
- Add and manage separate profiles (for example: *Owner (Main)*, *Glasses*, *Night Low-Light*, or additional authorized users).
- Enable, disable, rename, or remove individual profiles inside **FaceGuard Lock Manager**.

### 4. Camera Selection & Virtual Camera Filtering
- Auto mode prioritizes Windows Hello IR hardware first, then physical RGB webcams.
- Software virtual cameras (OBS Virtual Camera, Snap Camera, DroidCam, NVIDIA Broadcast, Iriun) are skipped in Auto mode and remain selectable via manual override.

### 5. Intruder Logs, Custom Tile Status, and Recovery
- **Minimal Lock Screen UI:** Displays a standard `"Enter password"` tile with independent Hide/Show toggles (plus **Hide All**) for verified notices, camera state, scanning prompts, profile names, hold timers, failure reasons, and USB notices.
- **Intruder Capture:** Saves JPEG snapshots and structured metadata (timestamp, block reason, similarity, spoof score) locally when blocked.
- **Emergency Recovery:**
  - **Emergency Override Password:** Temporarily reveals the native Windows password option for one login, then restores your previous hide settings automatically.
  - **Trusted USB Recovery Key:** Binds a physical USB drive (hardware bus check + Volume Serial + HMAC-SHA256) for camera-free unlock.
- **Anti-Lockout Safeguards:** Windows Safe Mode bypasses credential filtering automatically, and built-in sign-in options stay visible unless `FaceGuardService` is running with an enrolled vault.

---

## UI Screenshots

### FaceGuard Lock Manager Dashboard
<p align="center">
  <img src="assets/ui-dashboard.png" alt="FaceGuard Lock Manager Dashboard UI - Skillium Studio" width="680"/>
</p>

### Face IDs & Intruder Log Viewer
<p align="center">
  <img src="assets/ui-face-ids-and-intruders.png" alt="FaceGuard Face IDs and Intruder Viewer UI - Skillium Studio" width="840"/>
</p>

---

## Quick Start Installation

### Windows 10 / Windows 11 (x64)
1. **Single-File Installer:** Download **`FaceGuardLock-v2.0-Win64-Setup.exe`** from the **Releases** page and run it as Administrator.
   - Verifies every executable, DLL, and ONNX model against the bundled HMAC-SHA256 manifest before installation.
   *(Alternative: extract `FaceGuardLock-v2.0-Win64.zip` and run `Install-FaceGuard.exe`.)*
2. Open **FaceGuard Lock Manager** from the Desktop or Start Menu:
   - Click **Fresh Enroll**, enter your Windows/Microsoft Account password (sealed locally with DPAPI + PBKDF2-SHA256), set a FaceGuard PIN, and capture 10 face samples.
   - *(Windows 11 Passwordless Microsoft Accounts: disable "For improved security, only allow Windows Hello sign-in for Microsoft accounts on this device" under Windows Settings -> Accounts -> Sign-in options first.)*
   - Run **Test Camera Live (12s)** to confirm recognition and liveness scoring.
   - Configure an **Emergency Override Password** and/or **Trusted USB Recovery Key** before hiding Windows sign-in options.

### macOS & Linux
Native **macOS** (`Apple Silicon & Intel`) and **Linux** installers are planned for upcoming releases. **Windows 10 / 11 (x64)** is the current production release.

See the **[User Guide](docs/USER_GUIDE.md)** for detailed configuration options.

---

## Frequently Asked Questions

<details>
<summary><strong>Does FaceGuard Lock slow down low-end laptops?</strong></summary>

No. When unlocked, the camera remains off and the background service uses 0% CPU. During lock-screen verification, ONNX Runtime thread count and frame pacing scale to your CPU core count.
</details>

<details>
<summary><strong>Does it send camera frames or face data over the network?</strong></summary>

Never. All model inference (`YuNet`, `ArcFace ResNet-50`, `MiniFASNetV2`), credential sealing, and intruder snapshots stay local on your PC.
</details>

<details>
<summary><strong>Can a photo or phone screen unlock my PC?</strong></summary>

On RGB webcams, `MiniFASNetV2` checks for replay/print artifacts (`SPOOF_SUSPECTED`) and saves an intruder snapshot on failure. On Windows Hello IR sensors, near-infrared optics reject standard displays. Your PIN is always required alongside your face.
</details>

<details>
<summary><strong>What if my camera fails or I am in complete darkness without IR?</strong></summary>

1. Plug in your **Trusted USB Recovery Key** and enter your recovery code.
2. Enter your **Emergency Override Password** to restore the native Windows password tile for that login.
3. Boot into **Windows Safe Mode**, which disables custom filtering.
</details>

---

## License & Trademark

**FaceGuard Lock** is developed and published by **Skillium Studio** under [LICENSE](LICENSE). Personal use of official compiled binaries is free; reverse engineering, redistribution of modified builds, or commercial bundling is prohibited.

Copyright (c) 2026 Skillium Studio. All Rights Reserved.
