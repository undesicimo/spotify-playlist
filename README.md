# spotify-playlist

A small command-line tool for finding and editing your Spotify playlists. It uses the official Spotify Web API and prints JSON for shell scripts and agents. It runs on Linux with Python 3.8 or later and uses only the standard library.

## Install

```sh
git clone https://github.com/undesicimo/spotify-playlist.git
cd spotify-playlist
install -Dm755 spotify-playlist "$HOME/.local/bin/spotify-playlist"
```

Add `$HOME/.local/bin` to your `PATH` if needed, or run `./spotify-playlist` directly.

## Authorize

1. Create an app in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) and select **Web API**. The app owner needs Spotify Premium for a Development Mode app. If you authorize with a different account, add it under the app's **Users Management** settings. [Spotify quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes)
2. Add `http://127.0.0.1:18765/callback` to the app's redirect URIs. Copy the app's Client ID from Settings.
3. Run `spotify-playlist login YOUR_CLIENT_ID` and open the link it prints. After approving access, copy the full redirect address back into the terminal prompt. A browser connection error at the loopback address is expected because the CLI uses a copy-and-paste callback.

Authorization uses [OAuth with PKCE](https://developer.spotify.com/documentation/web-api/tutorials/code-pkce-flow) and needs only the Client ID. The CLI caches and refreshes its tokens in `${XDG_CONFIG_HOME:-$HOME/.config}/spotify-playlist/token.json` with file permissions `0600`.

## Commands

```sh
spotify-playlist list
spotify-playlist search "SIDEPIECE On My Mind"
spotify-playlist show PLAYLIST
spotify-playlist add PLAYLIST TRACK_URI
spotify-playlist add PLAYLIST TRACK_URI --position 0
spotify-playlist remove PLAYLIST TRACK_URI
spotify-playlist rename PLAYLIST "Friday Mix"
```

Use a Spotify ID, URI, or URL for `PLAYLIST`. For tracks and episodes, URIs or URLs retain the item type. A bare item ID is treated as a track. `add` appends by default and accepts a zero-based insertion position. `remove` removes every occurrence of each supplied item. Both accept up to 100 items per call.

Spotify limits playlist item access in Development Mode to playlists you own or collaborate on. If an edit has an uncertain outcome, inspect the playlist with `show` before retrying to avoid duplicate additions. [Spotify's Development Mode API changes](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide)

## License

[MIT](LICENSE)
