# Security & Privacy Policy - Skillium Studio

## Local-Only Processing
- **Zero Cloud Telemetry:** FaceGuard Lock makes no network connections, telemetry uploads, or cloud API requests during operation.
- **No Raw Face Photos Stored for Matching:** Enrollment saves encrypted biometric feature vectors inside a restricted local vault rather than keeping raw enrollment photos on disk.
- **Encrypted Credential Handling:** Enrolled unlock secrets and recovery keys are salted, stretched with modern key derivation, and sealed locally using OS-level hardware/system protection, with sensitive memory cleared after use.
- **Liveness & Anti-Spoof Defense:** Infrared (IR) sensors reject standard screens natively, while physical RGB cameras evaluate live facial cues to block printed photos and video replays.

## Package Integrity
- Official Windows releases verify package integrity before installation and during runtime so altered or corrupted builds cannot operate silently. Built-in Windows Safe Mode safeguards remain active so authorized owners always retain local recovery access.

## Reporting Security Issues
Please report any security, privacy, or integrity concerns privately through GitHub Security Advisories before public disclosure.
