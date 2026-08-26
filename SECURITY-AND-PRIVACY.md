# Security and privacy notes

- No RustDesk device ID, password, private server address, server key, log, or
  screenshot is intentionally included in this release.
- The binary is ad-hoc signed and not notarized. Verify `SHA256SUMS` before use.
- The compatibility build uses its own bundle identifier and configuration
  namespace; it does not intentionally reuse an installed official RustDesk
  profile.
- macOS privacy permissions are security boundaries. Grant only those required
  for remote control, and review them in System Preferences.
- Do not disable Gatekeeper globally as a routine installation step.
- For high-sensitivity environments, audit the patches and rebuild from the
  pinned upstream commits.
