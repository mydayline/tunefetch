<div align="center">

<img src="icon.png" alt="TuneFetch app icon" width="128">

# TuneFetch

**Discover. Stream. Save. Listen.**

An Android-first music player built with Flutter, from [Dayline](https://github.com/mydayline).

[**Website**](https://mydayline.github.io/tunefetch/) · [**Download APK**](https://github.com/mydayline/tunefetch/releases/download/v0.3.0/Tunefetch.apk) · [**All releases**](https://github.com/mydayline/tunefetch/releases)

</div>

TuneFetch brings independent music discovery and your own audio into one library that belongs to you. No TuneFetch account, advertising or analytics.

## Features

### Discover and search
- Browse [Audius](https://audius.co) charts, genres, artists, playlists and tracks
- Search Audius and YouTube Music together
- Import a Spotify playlist with your own bearer token
- Hand off track recognition to Shazam (asks for microphone permission)

### Play and organise
- Stream from Audius and supported YouTube results, or play your own files
- Reorder, shuffle and repeat the queue, with saved playback position
- Like tracks, build playlists and revisit your history
- Synced lyrics from [LRCLIB](https://lrclib.net), or paste your own
- Mini player, full player, notification controls and home-screen widget

### Your music and downloads
- Import audio files with their metadata and cover art
- Scan folders and play files in place; originals are never deleted
- Download provider-eligible tracks, with pause, resume, retry and Wi-Fi-only
- Export your library as JSON

### Sound and personalisation
- Equalizer (where Android provides it), volume boost, playback speed and sleep timer
- Light, dark and AMOLED themes with five accent colours
- Optional: ListenBrainz and Last.fm scrobbling, AI playlists, lyric translation and weather mixes (your own credentials where needed)

## Install

1. [Download TuneFetch 0.3.0](https://github.com/mydayline/tunefetch/releases/download/v0.3.0/Tunefetch.apk) (about 60 MB) on your Android phone.
2. Open the file and allow the install if asked.

SHA-256 of the 0.3.0 APK:

```
72fb47b9e3f485901bf2f47a47744aac50935f10046df15574e1b26811c9c9c6
```

## Status

TuneFetch is an early build and still being tested.

- Real-device Android checks, including playback and downloads, are still needed.
- Optional services have not been tested end to end with real credentials.
- YouTube Music support is unofficial, some tracks cannot be streamed in full, and using it may breach YouTube's terms.
- Provider availability can vary.

## Built with

Flutter, flutter_bloc (Cubit), go_router, just_audio, the Audius and LRCLIB public APIs, and local JSON persistence.

## Developer and feedback

Developed by [Dwaipayan Dutta](https://dwaipayandutta.github.io/).
Feedback and support: [mydayline@outlook.com](mailto:mydayline@outlook.com)
