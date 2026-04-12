# Private Vault

An Android video library app focused on privacy: encrypted storage, disguise, LAN sharing, and casting.

## Features

### Security & privacy

- **Video encryption** — ChaCha20 strong encryption or lightweight obfuscation; keys protected by Android Keystore
- **PIN lock** — PBKDF2 salted hashing with brute-force protection (progressive delay)
- **Biometrics** — Fingerprint / face unlock for quick access
- **Intruder detection** — Captures photos after repeated wrong PIN attempts
- **App disguise** — Can mimic calculator, weather, notes, and 5 other common apps; icon and name change
- **Screenshot protection** — `FLAG_SECURE` enabled by default to block screenshots and screen recording

### Playback

- **ExoPlayer** — Media3 ExoPlayer with broad format support
- **FFmpeg software decode** — Jellyfin FFmpeg decoder for more codecs
- **Background playback** — MediaSession for lock screen / notification / headset controls
- **Online subtitles** — Search and download via SubDL API
- **Playback modes** — Single, one-loop, list-loop, shuffle
- **Playback speed** — 0.25x – 3.0x
- **Aspect ratio** — Multiple modes
- **Audio tracks** — Switch tracks on multi-audio files
- **Swipe gestures** — Horizontal swipe to seek

### Sharing & casting

- **LAN sharing** — Built-in NanoHTTPD server; browser access on same Wi‑Fi (PIN protected)
- **DLNA** — Auto-discover DLNA devices on the LAN
- **Chromecast** — Google Cast Framework integration
- **LAN migration** — Streaming backup transfer with resume support

### Data management

- **Encrypted backup** — Full encrypted backup & restore (PBKDF2 key derivation + HMAC verification)
- **Import** — From gallery or “Open with” from file managers
- **Batch operations** — Batch delete and export

### Subscription tiers

| Feature | Free | Plus | Pro |
| -------- | ---- | ---- | --- |
| Video count | Up to 20 | Up to 100 | Unlimited |
| Import | Single | Batch | Batch |
| Export | ✗ | ✓ | ✓ |
| ChaCha20 encryption | ✗ | ✓ | ✓ |
| Biometric unlock | ✗ | ✓ | ✓ |
| Intruder detection | ✗ | ✓ | ✓ |
| Encrypted backup & restore | ✗ | ✓ | ✓ |
| LAN sharing | ✗ | ✗ | ✓ |
| App disguise | ✗ | ✗ | ✓ |
| Casting (DLNA / Chromecast) | ✗ | ✗ | ✓ |
| LAN migration | ✗ | ✗ | ✓ |

## Tech stack

| Category | Technology |
| -------- | ---------- |
| Language | Kotlin (JVM 17) |
| UI | Jetpack Compose + Material 3 |
| Architecture | MVVM + Repository + Hilt DI |
| Database | Room (with migrations) |
| Player | Media3 ExoPlayer + FFmpeg |
| Networking | Retrofit 2 + NanoHTTPD |
| Crypto | ChaCha20 + Android Keystore (AES-GCM) |
| Images | Coil |
| Casting | DLNA + Google Cast |
| Auth | BiometricPrompt |

## Build requirements

- **JDK** 17+
- **Android Studio** Hedgehog (2023.1.1) or newer
- **Android SDK** compileSdk 34, minSdk 26

## Build & run

```bash
# Clone
git clone <repo-url>
cd PrivacyVideoPlayer

# Debug install
./gradlew installDebug

# Release build
./gradlew assembleRelease
```

## Project layout

```
app/src/main/java/com/example/privacyvideoplayer/
├── data/
│   ├── cast/          # Chromecast & DLNA
│   ├── db/            # Room DB, DAO, entities
│   ├── encryption/    # ChaCha20, obfuscator, key management
│   ├── repository/    # Video, subtitle, import repositories
│   ├── server/        # NanoHTTPD LAN server
│   └── settings/      # Settings, Pro tier, user tier
├── service/           # MediaSession background playback
├── ui/
│   ├── lock/          # PIN lock screen
│   ├── player/        # Player UI
│   ├── pro/           # Subscription upgrade dialog
│   ├── settings/      # Settings UI
│   ├── share/         # LAN sharing UI
│   └── video/         # Video list UI
├── util/              # Helpers (formatting, network)
└── MainActivity.kt
```

## Documentation

- [Google Play listing materials](docs/GOOGLE_PLAY_LISTING.md)
- [Code review](docs/CODE_REVIEW.md)
- [Pro feature roadmap](docs/PRO_FEATURES.md)
- [Distribution plan](docs/DISTRIBUTION_PLAN.md)
- [Software copyright](docs/SOFTWARE_COPYRIGHT.md)

## License

Private project. All rights reserved.
