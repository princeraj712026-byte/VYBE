# VYBE — Android music app starter

Minimal-premium Android UI starter built with Kotlin and Jetpack Compose.

## Included
- Dark minimal home screen with animated page transitions
- Demo track list and search
- Liked songs
- Playlist-folder UI (sample folders)
- YouTube search handoff: opens YouTube search in the YouTube app or browser
- Offline screen with Android audio-file picker to add audio files already saved on the device

## Important limitations
- This is source code, not a compiled APK.
- Demo tracks are sample metadata; play/pause is UI state only, not real streaming.
- Playlist folders are currently sample UI, not yet persistent/editable playlists.
- Offline screen imports audio files already on the phone; it does not download songs from YouTube.
- VYBE cannot bypass YouTube ads, Premium requirements, or download restrictions.
- The YouTube button hands searches to YouTube; playback happens under YouTube's controls and terms.

## Build
Open in Android Studio, sync Gradle, install Android SDK platform 35 if prompted, then run the `app` configuration.

Package: `com.vybe.music`
