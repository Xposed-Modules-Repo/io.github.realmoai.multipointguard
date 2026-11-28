# Spotify Multipoint Guard

A Vector (libxposed API 101/102) module scoped to `com.spotify.music` that stops Bluetooth multipoint pause/resume loops when Spotify is open on both an Android phone and another device such as a laptop.

## How It Works

- Detects when Spotify on Android is mirroring remote Spotify Connect playback via `Notification.MediaStyle` subtext, `MediaSession.setPlaybackToRemote`, and `AudioManager.activePlaybackConfigurations` / `AAudio` checks.
- Clamps `MediaSession` `PlaybackState` from `PLAYING` / `BUFFERING` to `PAUSED` while playing on another device so Android Bluetooth AVRCP / LE Audio does not trick multipoint headphones into pausing playback.
- Drops incoming Bluetooth media key events, `MediaSession` transport callbacks, and `MediaButtonReceiver` broadcasts on the phone during remote playback while keeping in-app Spotify controls and local phone playback working normally.
- Includes a Miuix settings UI with live remote preference syncing, presets, an optional oscillation loop breaker, and opt-in local overrides.

## Requirements

- Rooted Android 8.1+ (API 27+)
- Vector (or another Xposed framework supporting libxposed API 101+)
- Official Spotify Android app (`com.spotify.music`)

## Links

- Source Code & Issues: https://github.com/realMoai/spotify-multipoint-guard
