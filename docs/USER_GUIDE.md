# FaceGuard Lock - User Guide (Skillium Studio)

## 1. Initial Setup (Windows 10/11)

1. Download **`FaceGuardLock-v2.0-Win64-Setup.exe`** from Releases and run it *(or extract `FaceGuardLock-v2.0-Win64.zip` and run `Install-FaceGuard.exe`)*.
   - The installer checks every binary and ONNX model against the bundled HMAC-SHA256 manifest before deploying to `C:\Program Files\FaceGuard`.
2. Open **FaceGuard Lock Manager** from your Desktop or Start Menu.
3. Click **Fresh Enroll / Re-Enroll Primary Face**:
   - Enter your current **Windows / Microsoft Account password** (sealed locally with Windows DPAPI + PBKDF2-SHA256).
   - *Microsoft Account Users on Windows 11:* If Windows rejects your Microsoft Account password due to Passwordless sign-in, open **Windows Settings -> Accounts -> Sign-in options**, turn **OFF** *"For improved security, only allow Windows Hello sign-in for Microsoft accounts on this device"*, sign out/in once with your password so Windows caches it locally, then retry Enroll.
   - Set a custom **FaceGuard Lock PIN / Password**.
   - Look at the live camera window to capture 10 varied head angles.
   - Optionally pair a **Trusted USB Flash Drive**.

---

## 2. Camera Selection & Infrared (IR) Priority

Inside **FaceGuard Lock Manager -> Camera Sensor**:
- **Auto (Prefer IR Hardware First, Skip Virtual)** *(Default)*: Uses Windows Hello / NIR infrared hardware if present, falling back to physical RGB webcams while ignoring virtual cameras such as OBS Virtual Camera or DroidCam.
- **Auto (Standard RGB Camera, Skip Virtual)**: Forces physical RGB webcam selection even if an IR sensor exists.
- **Manual Device Pick**: Select any specific USB, built-in, or virtual camera.

Live lock-screen status lines can be hidden or shown individually inside **Lock Screen Live Info Visibility**.

---

## 3. Policy & Accuracy Presets

### Multi-Face vs. Strict Solo-Owner Mode
- **Multi-Face Allowed:** Other people may appear in frame as long as an enabled Face ID matches and passes liveness checks.
- **Strict Solo-Owner Only:** Blocks unlock whenever another nearby person appears beside you.
  - **Bystander Ignore Distance (`Balanced 11%/28%` default):** Ignores small distant background faces while blocking close shoulder-surfers (**Strict `7%/22%`**, **Balanced `11%/28%`**, **Relaxed `15%/36%`**).

### Accuracy Strictness
- **Low-Light / Relaxed (`0.40`):** Forgiving threshold for dim RGB lighting.
- **Balanced / Smooth (`0.44`):** Balanced everyday recognition.
- **High Security (`0.46`, Recommended):** Pairs owner matching with `MiniFASNetV2` liveness (`0.42`).
- **Strict Security (`0.54`):** Higher cosine similarity and anti-spoof thresholds.

### Verified Hold & Auto-Learn Face ID
- **Verified Hold Time Frame (`0s` Off / `2s`-`8s`):** Holds verified status briefly after recognizing your face so looking down to type your PIN does not reset verification, or choose `Off (0s)` for immediate live-only checks.
- **Auto-Learn & Improve Face ID:** When enabled, appends up to `8` varied embeddings per profile only after **Face + PIN** unlock succeeds, guarded against drift by original enrollment anchors.

---

## 4. Managing Multiple Face IDs

Open **Manage Face IDs (Add / Name / Delete)** to add extra profiles (*Glasses*, *Hat*, *Office Lighting*, *Secondary Authorized User*). Rename, enable/disable, or delete profiles at any time.

---

## 5. Lock Screen Visibility & Emergency Recovery

Before hiding built-in Windows sign-in tiles:
1. Configure an **Emergency Override Password** (must differ from your FaceGuard PIN) and/or a **Trusted USB Key**.
2. Choose to hide **Windows Hello** only, **Windows Account Password** only, or **both**, and adjust **Lock Screen Live Info Visibility** toggles (or **Hide All**) on the `"Enter password"` tile.
3. Built-in safeguards:
   - **Windows Safe Mode** always restores default sign-in options.
   - Entering your **Emergency Override Password** re-enables the native Windows Password tile for one login and restores your hide policy afterward.
   - A paired **Trusted USB Drive** unlocks without camera verification.

---

## 6. Intruder Snapshots & Logs

Open **Open Intruder Photos & Logs** (or browse `C:\ProgramData\FaceGuard\intruders\`) to review captured snapshots, similarity values, liveness scores, and timestamps.

---

## 7. Upcoming Platforms

**Windows 10 / Windows 11 (x64)** is the current production release. Native **macOS** *(Apple Silicon & Intel)* and **Linux** installers are planned for upcoming releases.
