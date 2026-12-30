<h1 align="center">Vitrine</h1>

<p align="center">Spotify, in glass.</p>

<p align="center">
  <img src="https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=ios&logoColor=white" alt="iOS">
  <img src="https://img.shields.io/badge/Spotify-9.2.10-1ED760?style=for-the-badge&logo=spotify&logoColor=white" alt="Spotify 9.2.10">
  <img src="https://img.shields.io/badge/9.1.90-supported-555555?style=for-the-badge&logo=spotify&logoColor=white" alt="Spotify 9.1.90 supported">
  <img src="https://img.shields.io/badge/9.2.0%20%7C%209.2.2%20%7C%209.2.4%20%7C%209.2.6-likely%20works-555555?style=for-the-badge&logo=spotify&logoColor=white" alt="Spotify 9.2.0, 9.2.2, 9.2.4 and 9.2.6 likely work">
  <img src="https://img.shields.io/badge/Objective--C-3A95E3?style=for-the-badge&logo=apple&logoColor=white" alt="Objective-C">
  <img src="https://img.shields.io/badge/GitHub_Actions-2671E5?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/License-GPL_v3-blue?style=for-the-badge" alt="GPL-3.0">
</p>

<p align="center">
  <img src="docs/screenshots/now-playing.webp" width="16%" alt="Full screen player with lyrics">
  <img src="docs/screenshots/album.webp" width="16%" alt="Album">
  <img src="docs/screenshots/playlist.webp" width="16%" alt="Playlist">
  <img src="docs/screenshots/queue.webp" width="16%" alt="Queue">
  <img src="docs/screenshots/live-activity.webp" width="16%" alt="Live Activity on the lock screen">
  <img src="docs/screenshots/home.webp" width="16%" alt="Home">
</p>


Vitrine is a fork of [spoti.pw](https://github.com/skopevoj/spoti.pw) by Vojtěch Škopek, taken from
0.21.1 (commit `c790445`, 2026-09-23), the last version released under GPL-3.0, and modified since.


The redesign is `UIGlassEffect`, which only exists from iOS 26. Below that the Redesigned UI switch
turns it on only after a warning that it is untested there, and a launch with it that hangs goes back
to Spotify's own screens with everything else the mod adds on top. Both live in Settings → Vitrine settings.


### Signing

Sign with a bundle id matching your certificate's App ID. If it doesn't match, the app still works
but tapping the player on the lock screen won't open it — and it tells you on first launch which id
to use. In Feather, copy the App ID into **Identifier** and leave **PPQ protection** off; AltStore,
SideStore and Sideloadly get this right on their own.

The app keeps Spotify's bundle id, so it installs over the real Spotify.

## Credits

[cyan](https://github.com/asdfzxcvbn/pyzule-rw) injects, [Theos](https://theos.dev) builds, and
[FLEX](https://github.com/FLEXTool/FLEX), as hopeless's AutoFLEX build in `vendor/`, is the inspector
the view trees are read through. The ad blocking, the Premium state, and SponsorBlock are ported from
[EeveeSpotify Reincarnated](https://github.com/SideloadLabs/EeveeSpotifyReincarnated). Pixie, the download manager, is
[Glongq](https://github.com/Glongq)'s [Vitrine-Pixie](https://github.com/Glongq/Vitrine-Pixie). Clover, the shader effects,
is [SpyGdev](https://github.com/SpyGdev)'s [Clover](https://github.com/SpyGdev/Clover).
The AMLL lyrics source reads [AMLL TTML DB](https://github.com/amll-dev/amll-ttml-db) (CC0), lyrics its
contributors timed word by word.

GPL-3.0. Not affiliated with Spotify.
