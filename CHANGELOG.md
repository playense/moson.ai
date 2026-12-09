# Moson Helper

The app that connects your own Claude and your own Blender to your Moson account. Version in `desktop/VERSION`;
each version below becomes the GitHub release notes (scripts/publish_helper.sh).

## 0.3.0 · 2026-12-10
- **Windows:** Moson Helper for Windows 10 and 11. One file: run it and it installs itself (no admin needed),
  starts at login and sits in the notification area by the clock. Uninstall from Settings > Apps.
- **Mac:** signed and notarized by Apple, so it opens without a security warning.
- One-click connect on both: when the helper is running, the Moson website links it to your account by itself.
- Rendering with your own Blender no longer makes macOS ask about "modifying apps".
