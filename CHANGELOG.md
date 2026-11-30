# Changelog (Semantic Versioning)

## 0.4.0
- Fixed: monitoring did not start after pairing. Pairing now ends with both partners agreeing on both daily limits (the 4-digit code covers the keys AND the limits, so mismatched limits give different codes), and monitoring starts automatically on Finish
- Added: separate "Change daily limit" button; any change (up or down) needs the partner's code
- Changed: "Save limit & start monitoring" removed; "Start monitoring" only restarts after an approved stop
- Changed: stopping or unpairing switches monitoring off persistently, so it no longer auto-restarts

## 0.3.0
- Added: real two-device pairing via QR codes (each phone shows its key, the other scans), committed only after both confirm the same 4-digit code
- Added: stop-monitoring and unpair now require partner approval once paired
- Removed: all debug code (simulated partner, +5 min fallback, debug buttons)
- Added deps: ML Kit code scanner (Google Play services), ZXing core (QR rendering)

## 0.2.0
- Added: partner-approved unlock (HMAC challenge-response, 6-digit code, grants 5/10/15/30 min)
- Added: raising the daily limit requires partner approval once paired (lowering is free)
- Added: Android Keystore-backed non-exportable HMAC keys
- Added: debug "simulated partner" pairing + approve screen (debuggable builds only)
- Added: attempt limiting (5 per challenge) with escalating lockout
- Changed: block screen offers "Enter partner code" when paired
- Not yet: QR pairing transport (needs a second device), iOS, reboot restart

## 0.1.0
- Usage tracking, daily reset, overlay block, debug +5 min
