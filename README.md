# Key crates

Sorts your own Spotify and YouTube Music playlists into key blocks, in rising BPM order. Each person creates a Key crates username and password, then connects Spotify or YouTube Music inside their account. Every account has its own private library. The app reads playlist names and songs only.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/milan-jd/key-crates)

The button creates the site and its database. Then add these secrets in the Worker's settings. Never put them in this repository.

| Secret | From | Redirect address to register there |
| --- | --- | --- |
| `SPOTIFY_ID`, `SPOTIFY_SECRET` | developer.spotify.com/dashboard | `https://YOUR-SITE/callback/spotify` |
| `INVITE_CODE` | Optional. Any phrase you choose: only people who know it can create an account | none |
| `YOUTUBE_KEY` | Google Cloud, API key limited to the YouTube Data API. Opens playlist links, no Google login needed | none |
| `GOOGLE_ID`, `GOOGLE_SECRET` | Google Cloud, OAuth web client, YouTube Data API on | `https://YOUR-SITE/callback/youtube` |
