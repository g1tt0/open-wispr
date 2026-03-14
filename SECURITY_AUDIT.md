# Security Audit Report — open-wispr

**Date:** 2026-03-14
**Scope:** Full source code review (all Swift sources, scripts, configs, CI/CD)
**Version audited:** 0.26.0

## Summary

open-wispr is a **safe, privacy-focused** macOS voice dictation application. All speech processing happens locally via whisper.cpp. No telemetry, analytics, or data exfiltration detected.

## Network Activity

| Connection | Purpose | When |
|---|---|---|
| `huggingface.co` | Download whisper model | First run / model change only |

No other network activity. No telemetry, no phone-home, no analytics in the application binary.

## Permissions Required

| Permission | Reason | Necessary? |
|---|---|---|
| Microphone | Voice recording | Yes |
| Accessibility | Global hotkey detection | Yes |

Camera, location, contacts, and other permissions are **not** requested.

## File System Access

- `~/.config/open-wispr/config.json` — plaintext settings (no secrets)
- `~/.config/open-wispr/models/` — cached whisper models
- `~/.config/open-wispr/recordings/` — optional, disabled by default
- Temp WAV file — deleted immediately after transcription

## Process Execution

Only system utilities via array arguments (no shell injection risk):
1. `whisper-cli` / `whisper-cpp` — speech recognition
2. `/usr/bin/curl` — model download
3. `/usr/bin/which` — binary location
4. `/usr/bin/tccutil` — permission reset on upgrade

## Clipboard

Used for text insertion (Cmd+V paste). Previous clipboard contents are saved and restored after insertion.

## Dependencies

Zero external Swift packages. Only native macOS frameworks (AppKit, AVFoundation, Foundation, Carbon).

## Security Checks — All Clear

- [ ] No hardcoded credentials or API keys
- [ ] No obfuscated code or encoded payloads
- [ ] No eval() or dynamic code execution
- [ ] No auto-update mechanism
- [ ] No keylogging beyond hotkey detection
- [ ] No LaunchAgent/LaunchDaemon persistence
- [ ] No data sent to external servers
- [ ] No clipboard hijacking

## Recommendations

1. **Add checksum verification** for downloaded whisper models (SHA256 hash comparison)
2. The external dependency `whisper-cpp` (installed via Homebrew) is outside the scope of this audit

## Conclusion

**The application is safe to use.** The codebase is clean, transparent, and demonstrates excellent privacy practices. No malicious patterns detected.
