<div align="center">

# FaceGuard Lock
**by Skillium Studio**

### Offline Face Recognition Lock Screen, Anti-Spoofing, and Shoulder-Surfing Protection for Windows

[Download v2.0.4](https://github.com/skilliumstudio/FaceGuardLock/releases/latest) | [Capabilities](#key-capabilities) | [Screenshots](#ui-screenshots) | [Architecture](#architecture-overview) | [Interface](#control-center-layout) | [Install](#quick-start-installation) | [User Guide](docs/USER_GUIDE.md) | [Security](SECURITY.md) | [FAQ](#frequently-asked-questions)

</div>

---

> Supports built-in laptop webcams, external USB cameras, and Windows Hello Infrared (IR) sensors. Runs completely offline with 0% CPU usage while the desktop is unlocked.

## Comparison

| Feature | FaceGuard Lock | Stock Windows Hello | Basic Webcam Tools |
| :--- | :---: | :---: | :---: |
| Standard RGB & USB Webcams | Yes | No (IR required) | Yes |
| Automatic Hardware IR Priority | Yes | Yes | Rare |
| Liveness & Anti-Spoof Detection | Yes | Hardware IR only | Often missing |
| Solo-Owner Shoulder-Surfing Block | Yes | No | No |
| 0% Idle CPU While Unlocked | Yes | Yes | Often heavy |
| Multiple Named Face Profiles | Yes | Limited | Basic |
| Blocked Attempt Photo Log | Yes | No | Rare |
| Hardware-Bound USB Recovery | Yes | No | No |
| One-Time Emergency Password Reveal | Yes | No | No |

---

## Architecture Overview

```text
+-------------------------------------------------------------------------+
|                    FACEGUARD LOCK  -  AUTHENTICATION FLOW               |
|                        (100% Local / Zero Network Calls)                |
+-------------------------------------------------------------------------+

  [ 1. SENSOR SELECT ]       [ 2. SECURITY GATES ]       [ 3. UNLOCK ]
  +------------------+       +-------------------+       +---------------+
  | IR Camera (1st)  | ----> | Liveness Check    | ----> | PIN + Face ID |
  | RGB / USB Cam    |       | Anti-Spoof Filter |       | Local Vault   |
  | Virtual Cam Skip |       | Solo Bystander    |       | OS Sign-In    |
  +------------------+       +-------------------+       +---------------+
           |                           |                         |
           | Camera Offline / Dark     | Spoof / Stranger        | Valid
           v                           v                         v
  +------------------+       +-------------------+       +---------------+
  | Trusted USB Key  |       | Access Blocked +  |       | Desktop Open  |
  | Emergency Pass   |       | Snapshot Archived |       | (0% Idle CPU) |
  +------------------+       +-------------------+       +---------------+
```

---

## Key Capabilities

### 1. Biometric Face + PIN Defense
- **Infrared Priority + RGB Support:** Automatically selects hardware Infrared (IR) cameras when available, or uses standard RGB webcams with neural liveness detection to reject photos, printed images, and phone screen replays.
- **Verified Hold & Auto-Learning:** Configure instant live verification (`0s`) or a brief hold window (`2s-8s`) so looking down to type your PIN stays verified. Optional adaptive learning updates enrolled looks after verified PIN unlocks without adding scan delay.
- **Low-End Hardware Friendly:** Camera remains closed while unlocked (`0%` CPU). Verification pacing adapts automatically to your processor core count.

### 2. Strict Solo-Owner Mode (Shoulder-Surfing Protection)
- **Multi-Face Allowed:** Anyone can appear in frame as long as an authorized Face ID matches.
- **Strict Solo-Owner:** Rejects unlock whenever another nearby person appears beside you, with adjustable distance presets (**Strict**, **Balanced**, **Relaxed**) so people far across the room do not trigger false locks.

### 3. Multiple Named Face IDs
- Maintain separate profiles for different appearances or users (for example: *Owner (Main)*, *Glasses*, *Low-Light*, or *Secondary User*).
- Enable, disable, rename, or remove profiles anytime inside **FaceGuard Lock Manager**.

### 4. Camera Selection & Virtual Camera Filtering
- Auto mode prefers hardware IR sensors first, falls back to physical RGB cameras, and skips virtual software webcams (OBS Virtual Camera, Snap Camera, DroidCam, NVIDIA Broadcast, Iriun).
- Manual override lets you pick any connected camera directly.

### 5. Minimal Lock UI, Attempt Snapshots & Offline Recovery
- **Minimal Sign-In Tile & Stealth Controls:** Uses a standard `"Enter password"` lock-screen tile and lets you individually hide or show every live status item (`Owner verified`, `Camera active`, prompt text, profile name, mode tags, failure alerts, and USB notices) or hide all status lines with **Hide All**.
- **Blocked Attempt Logs:** Archives local snapshots and timestamps whenever a spoof, unrecognized person, or solo-mode violation is blocked.
- **Dual Recovery Safeguards:**
  - **Emergency Override Password:** Temporarily reveals the native Windows password option for one sign-in and automatically restores your hide policy afterward.
  - **Trusted USB Key:** Cryptographically binds a physical USB drive for camera-free emergency unlock in complete darkness or if hardware fails.

---

## Control Center Layout

```text
+-------------------------------------------------------------------------+
|  FACEGUARD LOCK MANAGER                         by Skillium Studio      |
+-------------------------------------------------------------------------+
|  STATUS     : Service Running  |  Active Camera  |  Sign-In Mode        |
|  POLICY     : Multi-Face Allowed  /  Strict Solo-Owner Only             |
|  PRESETS    : Bystander Cutoff (Strict / Balanced / Relaxed)            |
|               Accuracy Strictness (Low-Light / Balanced / High / Strict)|
|  HOLD & AI  : Verified Hold (0s - 8s)  |  Auto-Learn Face ID            |
|  CAMERA     : Auto IR-First  /  Auto RGB  /  Manual Device Selector     |
+-------------------------------------------------------------------------+
|  PROFILES, RECOVERY & LOCK SCREEN VISIBILITY                            |
|  [ Fresh Enroll / Re-Enroll ]   [ Manage Face IDs (Add/Name/Delete) ]   |
|  [ Test Camera Live (12s) ]     [ Setup Trusted USB ]  [ Emergency Pwd ]|
|  [ Hide Windows Hello ]  [ Hide Windows Password ]  [ Stealth Toggles ] |
+-------------------------------------------------------------------------+
```

---

## UI Screenshots

### FaceGuard Lock Manager Dashboard
<p align="center">
  <img src="assets/ui-dashboard.png" alt="FaceGuard Lock Manager Dashboard - Skillium Studio" width="680"/>
</p>

### Face IDs & Intruder Log Viewer
<p align="center">
  <img src="assets/ui-face-ids-and-intruders.png" alt="FaceGuard Face IDs and Intruder Viewer - Skillium Studio" width="840"/>
</p>

---

## Quick Start Installation

### Windows 10 / Windows 11 (x64)
1. Download **[FaceGuardLock-v2.0.4-Win64-Setup.exe](https://github.com/skilliumstudio/FaceGuardLock/releases/latest/download/FaceGuardLock-v2.0.4-Win64-Setup.exe)** *(or download `FaceGuardLock-v2.0.4-Win64.zip` from the [Releases page](https://github.com/skilliumstudio/FaceGuardLock/releases/latest), extract it, and run `Install-FaceGuard.exe`)* as Administrator.
   - *First-run Windows SmartScreen prompt:* Because the installer is not EV code-signed yet, click **More info -> Run anyway** if Windows prompts on first launch.
2. Open **FaceGuard Lock Manager** from your Desktop or Start Menu:
   - Click **Fresh Enroll**, verify your Windows account password, set a FaceGuard PIN, and complete the 10-angle live camera capture.
   - *(Windows 11 Passwordless Microsoft Account users: disable "For improved security, only allow Windows Hello sign-in for Microsoft accounts on this device" under Windows Settings -> Accounts -> Sign-in options first.)*
   - Run **Test Camera Live (12s)** to confirm recognition and liveness checks.
   - Set an **Emergency Override Password** and/or **Trusted USB Key** before hiding built-in Windows sign-in options.

<details>
<summary><strong>Verify Release Checksums (SHA-256)</strong></summary>

Compare the downloaded file hash in Windows Terminal (`Get-FileHash .\FaceGuardLock-v2.0.4-Win64-Setup.exe -Algorithm SHA256`):

| File | SHA-256 |
| :--- | :--- |
| `FaceGuardLock-v2.0.4-Win64-Setup.exe` | `f7da0d1e80a46b4d2082e7015f6b231342688145feb69cbc070eb3ac6c21888a` |
| `FaceGuardLock-v2.0.4-Win64.zip` | `d5dab596a35e071d425134e3c6bce80bab87801c683d53328243d366b4c0bf1e` |

</details>

### Upcoming Platforms
Native **macOS** (`Apple Silicon & Intel`) and **Linux** releases are planned for upcoming versions. **Windows 10 / 11 (x64)** is the current production release.

Read the full **[User Guide](docs/USER_GUIDE.md)** for step-by-step setup and troubleshooting.

---

## Frequently Asked Questions

<details>
<summary><strong>Does FaceGuard Lock slow down low-end or budget laptops?</strong></summary>

No. When unlocked, the camera is closed and CPU usage stays at 0%. During active lock-screen scanning, processing threads and frame intervals adapt automatically to your CPU core count.
</details>

<details>
<summary><strong>Does it upload camera frames or face templates to the cloud?</strong></summary>

Never. All biometric matching, credential sealing, and blocked-attempt snapshots stay strictly local on your machine with no external telemetry.
</details>

<details>
<summary><strong>Can someone hold up a photo or phone video to unlock my PC?</strong></summary>

No. Physical RGB cameras run liveness anti-spoof checks to block screens and prints, and Infrared (IR) sensors reject standard flat displays natively. Your FaceGuard PIN is always required together with live face verification.
</details>

<details>
<summary><strong>What if my camera breaks or I am in complete darkness without IR?</strong></summary>

1. Plug in your paired **Trusted USB Key** and enter your recovery code.
2. Or enter your **Emergency Override Password** to reveal the native Windows password option for that unlock.
3. As a last resort, Windows Safe Mode bypasses third-party lock-screen filters so you can sign in with your Windows password.
</details>

---

## License & Trademark

**FaceGuard Lock** is developed and published by **Skillium Studio** under [LICENSE](LICENSE). Personal use of official compiled binaries is free; reverse engineering, redistribution of modified builds, or commercial bundling is prohibited.

Copyright (c) 2026 Skillium Studio. All Rights Reserved.
