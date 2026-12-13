# FaceGuard Lock - Complete User Guide (Skillium Studio)

This guide covers installation, initial enrollment, camera and policy tuning, multi-profile management, lock-screen stealth options, recovery setup, and troubleshooting on Windows 10 / 11 (x64).

---

## 1. Installing FaceGuard Lock

1. Download **[FaceGuardLock-v2.0.4-Win64-Setup.exe](https://github.com/skilliumstudio/FaceGuardLock/releases/latest/download/FaceGuardLock-v2.0.4-Win64-Setup.exe)** *(or download `FaceGuardLock-v2.0.4-Win64.zip` from [Releases](https://github.com/skilliumstudio/FaceGuardLock/releases/latest), extract all files into one folder, and run `Install-FaceGuard.exe`)*.
2. If Windows SmartScreen appears on first launch, click **More info -> Run anyway**, then accept the Administrator (UAC) prompt. *(You can verify the SHA-256 checksum listed in the main README and Release page first.)*
3. The installer verifies package integrity automatically, sets up the background verification service and lock-screen provider, and adds a **FaceGuard Lock Manager** shortcut to your Desktop and Start Menu.

> **Do not hide default Windows sign-in options right away.** Enroll your face, test live recognition, and set up at least one recovery method first.

---

## 2. First-Time Enrollment

1. Open **FaceGuard Lock Manager** from your Desktop or Start Menu.
2. Click **Fresh Enroll / Re-Enroll Primary Face**.
3. Enter your **current Windows / Microsoft Account password** when prompted *(this is NOT your Windows Hello numeric PIN)*. FaceGuard seals it locally so Windows can complete sign-in once both your face and FaceGuard PIN pass.
   - **Windows 11 Microsoft Account (Passwordless) Fix:** If Windows rejects your password because Passwordless sign-in is active:
     1. Open **Windows Settings -> Accounts -> Sign-in options**.
     2. Turn **OFF** *"For improved security, only allow Windows Hello sign-in for Microsoft accounts on this device"*.
     3. Lock or sign out of Windows once and sign back in using your Microsoft Account **password** so Windows refreshes your local credential cache.
     4. Return to **FaceGuard Lock Manager** and retry **Fresh Enroll**.
4. Choose your **FaceGuard Lock PIN / Password** (supports letters, numbers, or symbols).
5. Look naturally at the live camera preview window as it captures 10 slightly varied head angles:
   - Sit within normal laptop viewing distance in decent lighting.
   - Make sure only **one face** is in frame (capture pauses automatically if another person walks behind you or no real face is detected).
   - Slightly tilt or turn your head a few degrees between samples so everyday posture changes stay reliable.

*(If you already enrolled before and only want to update your face samples without re-entering your Windows password, choose **Face-Only Re-Enroll** when prompted and confirm with your current FaceGuard PIN.)*

---

## 3. Selecting & Testing Your Camera

Under **Camera Sensor**:
- **Auto (Prefer IR Hardware First, Skip Virtual)** *(Default)*: Automatically uses a Windows Hello Infrared (IR) sensor if your laptop/webcam has one, or falls back to your built-in/USB RGB webcam while ignoring virtual software cameras (OBS Virtual Camera, Snap Camera, DroidCam, NVIDIA Broadcast, Iriun).
- **Auto (Standard RGB Camera, Skip Virtual)**: Uses physical RGB webcams even on devices that also have an IR camera.
- **Manual Device Selection**: Pick a specific camera directly from the dropdown (click **Refresh** after plugging in a USB webcam).

Click **Save & Apply Settings Instantly**, then click **Test Camera Live (12s)** to see your live bounding box, recognition status, and liveness verification before locking your PC.

---

## 4. Recognition Policy, Hold Timer & Auto-Learning

Under **Face Recognition & Camera Policy**:

### Multi-Face vs. Strict Solo-Owner Mode
- **Multi-Face Allowed (Default):** Other people may pass behind you or appear in frame as long as an enabled Face ID matches you.
- **Strict Solo-Owner Only:** Blocks unlock whenever another nearby person is visible in frame (shoulder-surfing protection).
  - **Bystander Ignore Distance:**
    - **Strict:** Blocks almost anyone visible in the room.
    - **Balanced (Recommended):** Blocks people standing near/beside your screen while ignoring small distant figures across a room.
    - **Relaxed:** Only blocks people standing right beside you.

### Face Accuracy Strictness
- **Low-Light / Relaxed:** Most forgiving threshold for dim rooms or basic webcams.
- **Balanced / Smooth:** Steady everyday recognition if slight angle/lighting changes happen often.
- **High Security (Recommended):** Balanced match strictness and strong liveness protection against photos/screens.
- **Strict Security:** Tightest identity and anti-spoof verification.

### Verified Hold Time Frame & Auto-Learning
- **Verified Hold Time Frame (`Off 0s` / `2s` / `4s Recommended` / `6s` / `8s`):**
  - When set to `2s`-`8s`, once your face is verified, FaceGuard holds verified status briefly so looking down at your keyboard to type your PIN or press Enter never drops verification mid-keystroke.
  - Set **Off (0s)** if you want live continuous presence required up to the moment you submit.
- **Auto-Learn & Improve Face ID on Unlock:**
  - When enabled, FaceGuard gradually adapts your active Face ID to natural lighting, aging, and daily appearance shifts **only after a valid Face + PIN unlock succeeds**. It ignores near-duplicate angles and prevents unrelated faces from poisoning your profile.

Always click **Save & Apply Settings Instantly** after changing policy controls.

---

## 5. Managing Multiple Face IDs

Click **Manage Face IDs (Add / Name / Delete)** to maintain multiple profiles:
- **+ Add New Face ID:** Add extra profiles for different looks or environments (for example: *Glasses*, *No Glasses*, *Night Lighting*, or a trusted secondary user).
- **Rename Face ID:** Give each profile a clear display name.
- **Toggle:** Temporarily enable or disable a specific Face ID without deleting it.
- **Delete:** Permanently remove an unused profile *(cannot delete the final remaining Face ID while vault protection is active)*.

---

## 6. Lock Screen Visibility & Stealth Controls

FaceGuard Lock uses a clean native `"Enter password"` lock-screen tile. Under **Lock Screen Sign-In Visibility**:

1. **Before hiding built-in Windows tiles**, make sure:
   - Your camera test passes reliably, and
   - At least one emergency recovery option (Section 7) is configured.
2. Check **Hide Windows Hello (PIN / Biometrics)** and/or **Hide Built-in Windows Password** (or leave both unchecked for Dual-Tile Test Mode), then click **Apply Lock Screen Visibility Settings**.
3. **Lock Screen Live Info Visibility (Stealth Toggles):**
   You can hide or show every individual status line shown on the lock screen:
   - **Hide 'Owner verified'**
   - **Hide 'Camera active'**
   - **Hide 'Look at camera'**
   - **Hide Profile Name**
   - **Hide [IR] / Solo / Hold**
   - **Hide Scan Failures**
   - **Hide Hardware / USB Notices**
   - Or check **Hide ALL Live Status Info (Stealth)** to suppress all lock-screen status notices.

---

## 7. Setting Up Emergency Recovery

Configure at least one recovery method right after enrolling:

### Emergency Override Password
1. Click **Set Emergency Password** and enter a dedicated override secret *(must be different from your regular FaceGuard PIN)*.
2. On the Windows lock screen, if your camera is blocked or unavailable, type your **Emergency Override Password** into the FaceGuard password box and press Enter.
3. FaceGuard immediately restores the built-in **Windows Account Password** option for that single sign-in so you can unlock with your Windows password, and **automatically re-applies your previous hide policy** after you log in.

### Trusted USB Recovery Key
1. Plug in an empty or everyday physical USB flash drive (not a phone/virtual drive) and click **Setup Trusted USB Key**.
2. Choose your drive letter, verify your Windows password, and set a **USB Recovery Code**.
3. On the lock screen in pitch darkness or without a camera, plug in that paired USB drive and enter your recovery code in the FaceGuard box to unlock.

### Last-Resort Safe Recovery
If you ever forget both your FaceGuard PIN and your Emergency Override Password and lose your USB drive, rebooting into **Windows Safe Mode** restores built-in Windows sign-in options so you can log in normally and reset or uninstall FaceGuard.

---

## 8. Reviewing Blocked Attempts (Intruder Photos)

Click **Open Intruder Photos & Logs** to inspect rejected unlock attempts:
- Select any entry in the list to see the captured snapshot, timestamp, and reason (for example, spoof blocked, unrecognized face, or Solo-Owner multi-face block).
- Use **Clear Logs & Photos** anytime to purge saved captures.

---

## 9. Troubleshooting & Uninstalling

- **"Background Service Offline" or "Waiting for service":** Wait a few seconds after boot for the background service to finish loading models, or restart the PC once. If the issue persists after a Windows update, re-run the installer as Administrator (your enrolled profiles stay intact unless you uninstall with data purge).
- **"Password mismatch" on the lock screen:** Occurs if you changed your Windows / Microsoft Account password recently. Open **FaceGuard Lock Manager -> Fresh Enroll / Re-Enroll Primary Face** to re-seal your updated Windows password.
- **Camera busy or dark preview:** Check Windows **Privacy & Security -> Camera** permissions to allow desktop apps, unplug/replug external USB cameras, and click **Refresh** in Camera Sensor.
- **Uninstalling:** Click **Uninstall FaceGuard** at the bottom of **FaceGuard Lock Manager** (or run the uninstaller shortcut/executable in the release folder as Administrator). All custom credential filters are removed automatically and default Windows Hello / Password tiles are restored immediately.

---

## 10. Upcoming Platforms

**Windows 10 / Windows 11 (x64)** is the current production release. Native **macOS** *(Apple Silicon & Intel)* and **Linux** installers are planned for upcoming releases.
