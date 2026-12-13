# Security Model & Privacy Policy - Skillium Studio

## Local Biometric Data & Storage
- **No Network Calls:** FaceGuard Lock makes no external telemetry, analytics, or cloud requests during operation.
- **Embedding-Only Matching:** Enrollment stores normalized 512-dimensional float feature vectors inside an encrypted local vault (`C:\ProgramData\FaceGuard\vault.dat` on Windows, `/etc/faceguard/vault.dat` on macOS).
- **Cryptography & Memory Hygiene:**
  - PINs, recovery codes, and emergency override passwords use **PBKDF2-SHA256** (`120,000` iterations, per-secret salt, and domain separation).
  - Sealed logon passwords use **Windows DPAPI (`CRYPTPROTECT_LOCAL_MACHINE`)** on Windows and **AES-256-CBC + HMAC-SHA256 (`CommonCrypto`)** keyed from `/etc/faceguard/master.key` on macOS.
  - Sensitive heap and stack buffers are cleared via `SecureZeroMemory` / `memset_s`.
- **Distribution Integrity Verification:**
  - Release packages ship native x64 binaries verified via randomized HMAC-SHA256 manifests (`integrity.sha256`), cross-pinned executable hashes, named-pipe server path checks, and runtime anti-tamper guards. If any core file or model is modified or missing, biometric unlock halts while keeping default OS sign-in safeguards intact.

## Reporting Vulnerabilities
Please report security or integrity findings privately via GitHub Security Advisories before public disclosure.
