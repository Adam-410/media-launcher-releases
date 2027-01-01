# Media Launcher

Local media library manager, private network streaming hub, and player launcher with automated metadata, artwork, and an Android Companion app.

[![Desktop Release](https://img.shields.io/badge/Desktop-v1.10.0-green.svg)](https://github.com/Adam-410/media-launcher-releases/releases/tag/v1.10.0)
[![Android Companion](https://img.shields.io/badge/Android-v0.5.0-green.svg)](https://github.com/Adam-410/media-launcher-releases/releases/tag/android-v0.5.0)
[![Windows](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-blue.svg)](https://github.com/Adam-410/media-launcher-releases/releases/tag/v1.10.0)
[![Android](https://img.shields.io/badge/Platform-Android%208.0%2B%20ARM64-green.svg)](https://github.com/Adam-410/media-launcher-releases/releases/tag/android-v0.5.0)

---

## Overview

Media Launcher turns your local movies, TV shows, and anime into a clean, fast, and searchable personal catalog—without cloud accounts, tracking, or subscriptions.

Point Media Launcher at your media folders on Windows to automatically organize seasons and story arcs, fetch synopses, ratings, posters, and banners, track your watch progress, and stream directly to other Windows PCs or your Android phone and tablet over your home network.

## Downloads & Installation

Get the latest installers from the [Releases page](https://github.com/Adam-410/media-launcher-releases/releases):

| Platform | Version | Download | Release Notes |
| --- | --- | --- | --- |
| **Windows Desktop (64-bit, Stable)** | `v1.10.0` | [`media-launcher_1.10.0_x64-setup.exe`](https://github.com/Adam-410/media-launcher-releases/releases/download/v1.10.0/media-launcher_1.10.0_x64-setup.exe) | [v1.10.0 Release Notes](https://github.com/Adam-410/media-launcher-releases/releases/tag/v1.10.0) |
| **Android Companion (Stable, ARM64)** | `v0.5.0` | [`media-launcher_0.5.0_arm64.apk`](https://github.com/Adam-410/media-launcher-releases/releases/download/android-v0.5.0/media-launcher_0.5.0_arm64.apk) | [android-v0.5.0 Release Notes](https://github.com/Adam-410/media-launcher-releases/releases/tag/android-v0.5.0) |

### Windows Desktop Setup

1. Download [`media-launcher_1.10.0_x64-setup.exe`](https://github.com/Adam-410/media-launcher-releases/releases/download/v1.10.0/media-launcher_1.10.0_x64-setup.exe) and run the installer.
2. Launch **Media Launcher** and add your movie, series, or anime folders in **Settings → Library**.
3. Wait for the initial scan and metadata match to finish, then click any title to view details or start watching.

### Android Companion Setup & Pairing

1. Download [`media-launcher_0.5.0_arm64.apk`](https://github.com/Adam-410/media-launcher-releases/releases/download/android-v0.5.0/media-launcher_0.5.0_arm64.apk) on your Android 8.0+ (ARM64) phone or tablet and install it (allow **Install unknown apps** when prompted).
2. On your Windows PC, open **Settings → Sharing** and turn on library hosting.
3. On Android, pick your nearby PC for one-tap push pairing (confirm the matching 6-digit visual code on both screens—no typing required), or use **Scan QR code** or manual numeric code entry as a fallback.

## Features

### Library & Views

- **Fast search & responsive poster grid**: Search instantly across your entire library and browse 2:3 poster cards in **Large** or **Compact** grid density, or switch to a **List** layout.
- **Media filters, User Lists & sorting**: Filter by **All**, **Movies**, **Series**, or **Anime**, narrow by genres, connected host PCs, or grouped **Status** and **Custom lists**, sort by title, year, rating, or date added, and organize titles into **Watching**, **Watched**, **Planning**, or custom lists (whole-series or season-specific).
- **Continue Watching shelf**: Pick up right where you left off from a widescreen 16:9 shelf with progress bars and season-specific banner artwork.
- **Rich detail views**: Read expandable synopses, browse separated **Main Seasons** and **Specials & Extras**, track missing episodes (`found / expected`), jump through long seasons with range chips (`1–25`, `26–50`, …), browse chronological story arcs, mark episodes or whole seasons watched (with quick **Undo**), and preview or revert season reorganizations.
- **Multi-PC unified library**: Combine local folders and shared libraries from multiple paired PCs in one view, automatically merging matching titles across hosts while remembering your preferred playback source per title.
- **Offline resilience**: Browse cached remote catalogs even while a host PC is offline, with automatic sync recovery as soon as your app returns to the foreground or reconnects to Wi-Fi.

### Android Mobile Companion & Remote Control

- **Safe, read-only companion**: Browse and stream your desktop library from your phone or tablet with zero risk of accidentally editing metadata or altering files on your PC.
- **Two modes in one app**: Switch anytime between **Streaming Mode** (watch directly on your Android screen with on-device Continue Watching history) and **Remote Mode** (control Host PC playback—including fullscreen toggling and clear **Stop remote playback** controls—from the couch with live-synced Host Continue Watching history, inline host switching, and player selection from **Settings → Playback** or the Library **Remote** toggle).
- **Per-device access controls & two-way unpair**: Choose whether each paired device can **Allow streaming**, **Allow remote control**, or both in **Settings → Host Connection**—changes, host watch-history cleanup, and unpair actions synchronize immediately in both directions between Android and your Host PC.
- **Built-in mobile player**: Hardware-accelerated playback with Clear frosted-glass HUD, quick **Video display**, **Quality**, and **Lock screen** top-bar buttons, two-finger pinch-to-zoom display switching (**Fit**, **Fill**, **Stretch**), **Previous** and **Next episode** transport controls, auto-rotation that holds orientation while locked, live seek-delta previews, clickable `-MM:SS` remaining-time toggle, episode previews, side vertical swipe gestures for volume and brightness, incremental ±5s double-tap seeking, audio and subtitle track selection (including custom fonts for anime subtitles and explicit **Off** preference), **Timing & Style** subtitle sync (`±5000ms`) and live size preview (`75%–150%`), friendly plain-English error popups, and a live reconnect countdown banner if Wi-Fi drops briefly.

### Local Network Sharing & Streaming

- **One-tap push, QR & numeric-code pairing**: Connect phones, tablets, TVs, and PCs directly over your LAN with one-tap push approval and a matching 6-digit visual verification code, plus **Pair with QR code** and **Pair with numeric code** modal fallbacks—no accounts or plaintext passwords required.
- **Original & adaptive quality streaming (with 10-bit HEVC)**: Stream byte-identical **Original** files with zero transcode loss, or pick from 8 quality tiers (`Original`, `16 Mbps`, `12 Mbps`, `8 Mbps`, `4 Mbps`, `2 Mbps`, `1 Mbps`, `512 Kbps`) with optimized H.264/H.265 and 10-bit HEVC support. Tiers above a video's native bitrate are hidden automatically, and switching quality mid-stream keeps your timestamp, tracks, and subtitle offset intact.
- **Fast seek & pre-buffering**: Responsive seeking for both direct Original playback and on-demand 4-second HLS transcoding, with audio compatibility handling and extracted subtitle sidecars.

### Smart Recognition & Metadata

- **Clean title parsing**: Automatically strips release tags, hashes, codecs, and resolution noise while recognizing multi-episode files, story arcs, openings/endings, OVAs, specials, and companion movies.
- **Keyless automatic metadata**: Pulls descriptions, release years, ratings, episode counts, posters, and banners automatically from TVMaze and AniList—no API keys needed.
- **Safe drive handling & manual fixes**: Disconnected external drives never erase cached entries, and you can edit titles, media types, or provider IDs anytime from the details screen.

### Video Playback

- **Built-in & external players (Windows)**: Enjoy a hardware-accelerated **In-App Player** (`libmpv`) with a cinema-dark floating frosted-glass top bar, clustered bottom-dock controls, **Previous** and **Next episode** navigation alongside chapters, grouped **Player settings** beside audio, subtitle, and quality menus, auto-hiding controls, silent playback/volume/track shortcuts with a corner skip indicator, buffering indicator, ±5s/±10s/±30s jumps, clickable remaining-time (`-MM:SS`) toggle, on-screen audio/subtitle switch notices, sync sliders with inline reset, single-window tray restoration, and automatic next-episode countdown—or launch locally or via synced **Remote mode player** in **VLC**, **MPC-HC**, **System default**, or a **Custom executable** from **Settings → Playback**.
- **Seamless watch history**: Continuous progress tracking remembers your exact timestamp across built-in and external players so Continue Watching stays accurate.

### Themes, Accessibility & Gamepad Support

- **4 unified Dark & Light theme families**: Switch between **Dark** and **Light** modes across **Atmospheric Glass** (default), **Obsidian Emerald**, **Neon Rose**, and **High Contrast**, keeping video player overlays cinema-dark.
- **Adjustable text size & density**: Choose from 4 text scale sizes (`Small`, `Medium`, `Large`, `Extra Large`) without layout overflow.
- **Controller & D-pad ready**: Navigate menus, scrub timelines (±10s), and control playback with PlayStation, Xbox, or generic USB/Bluetooth gamepads, complete with matching button prompts and 4-step stick calibration.

## Keyboard Shortcuts

| Shortcut | Context | Action |
| --- | --- | --- |
| `/` or `Ctrl+K` | Global | Focus search bar |
| `Arrow Keys` | Library | Move across cards |
| `Enter` | Focused card | Open title details |
| `Space` or `P` | Focused card | Play or resume |
| `Home` / `End` | Card group | Jump to first / last card |
| `Escape` | Global | Clear search or close active modal / player |
| `Space` or `K` | Player | Play / Pause |
| `ArrowLeft` / `J` | Player | Seek backward 10s |
| `ArrowRight` / `L` | Player | Seek forward 10s |
| `ArrowUp` / `ArrowDown` | Player | Volume up / down |
| `M` | Player | Toggle mute |
| `F` | Player | Toggle fullscreen |
| `A` / `S` | Player | Cycle audio / subtitle track |

*(All player shortcuts can be customized in **Settings → Keyboard shortcuts** on Windows.)*

## Automatic Updates & Release Channels

- **In-app update checks**: Check for updates manually or automatically on launch in **Settings → Application updates** on both Windows and Android.
- **Stable & Beta channels**: Stay on **Stable** releases or opt into **Beta** pre-releases at any time.
- **Signed & resumable downloads**: Every Windows installer, section update, patch, and Android APK is verified against its Minisign cryptographic signature (`.sig`) before installation. Downloads support resuming if interrupted, reuse unchanged sections when possible, and prompt cleanly for the full installer on major compatibility updates.
- **Safe installs, stream continuity & startup recovery**: On Windows, updates preserve active remote streams across Host PC restarts and offer direct one-click installation with stream-aware caution prompts when someone is watching, while **Settings → Application updates** shows what changed since your previous version. If stored data cannot be loaded or was saved by a newer version, Media Launcher opens in read-only recovery mode without altering existing files. On Android, the app guides you through enabling **Install unknown apps** if needed before launching the verified APK installer.

## Privacy & Security

- **100% local ownership**: Your media index, watch history, watchlists, and settings stay on your own devices—there is no telemetry or cloud account.
- **Encrypted LAN connections**: Device-to-device streaming and remote control use TLS with mutual certificate pinning and cryptographic PIN pairing.
- **Protected credentials**: Pairing tokens and device secrets are encrypted using Windows DPAPI on Desktop and Android Keystore AES-GCM on Android.
- **Signed releases**: Official installers and APKs ship with matching `.sig` files and are verified automatically by the built-in updater.

## Help & Reporting Issues

- Found a bug or need help? Open an issue on [GitHub Issues](https://github.com/Adam-410/media-launcher-releases/issues).
- If you are reporting a playback, scanning, or streaming problem on Windows, you can export a redacted diagnostic package from **Settings → Streaming & diagnostics** (file paths, credentials, and personal queries are stripped automatically).

## License

MIT License. Includes dynamically loaded `libmpv` playback components licensed under **LGPLv2.1+** (details and library attribution are available in **Settings → Playback → Open Source Licenses**).
