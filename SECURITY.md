# Security

## Reporting a problem
Please do not open a public issue for a security problem. Use the "Report a vulnerability" button on the Security tab of this repository.

## Known limits (stated openly)
- Builds are signed ad-hoc (no Apple Developer ID) and are **not notarised**. macOS warns when you first open them.
- The updater checks a SHA-256 published on the same GitHub release as the download. It protects against a damaged download, not against someone who takes over the publishing GitHub account. Only install Indra from this repository.
- Secrets are stored in owner-only files, not the Keychain (see PRIVACY.md).
- A launch-time signature check detects damaged or naively modified copies; it cannot stop someone who re-signs the app.
- Face Lock is a convenience feature, not a security product. Face recognition can make mistakes. Do not rely on it to protect sensitive data.
- Indra uses private macOS interfaces for the lock screen and notch. A macOS update can break features.
- The WhatsApp page uses an unofficial library and may break the WhatsApp terms of service. Your WhatsApp account could be limited or banned. Use it at your own risk.
