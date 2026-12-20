# Privacy notice

Indra runs on your Mac. The developer runs no server, has no accounts and receives no data from the app. There is no analytics and no advertising.

| Data | Why | Where it stays |
|---|---|---|
| Camera images and face samples (biometric) | Face Lock, only after you turn it on and enrol | This Mac only, encrypted. Deleted by Settings > General > Clear all data |
| Mac login password | To type it on the lock screen after a face match | This Mac only, encrypted (see the note below) |
| Location | Weather; Face Lock trusted places | This Mac only. The weather lookup sends coordinates (or, if Location is off, your IP address) to Open-Meteo / ipwho.is |
| Contacts, Calendar, Reminders | Names on notifications; calendar page | Read on this Mac, never uploaded |
| Microphone | Voice messages you choose to record | Sent only to the chat you send it to |
| Song title and artist | Lyrics (LRCLIB) and artwork (Apple iTunes Search) | Sent to those services |
| Spotify sign-in | Queue and library controls, only if you connect | Refresh token on this Mac |
| WhatsApp / iMessage | Showing messages and calls in the notch | Messages go between your Mac and WhatsApp / Apple. Indra does not store them or log their text |

**Note on stored secrets.** Indra keeps its secrets (Face Lock key and password, Spotify token, update token) in owner-only files in `~/Library/Application Support/Indra/Secrets`, not in the macOS Keychain. Anyone or any program that can read your user files could read them. Do not use Face Lock on a Mac that other people or untrusted software can access.

You can withdraw consent at any time: turn the feature off in Indra's Settings or in macOS Privacy & Security, and delete everything with "Clear all data". For privacy requests open a GitHub issue titled "Privacy request" (do not put personal data in it).
