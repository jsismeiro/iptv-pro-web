# IPTV Pro — Web Edition

Live TV, movies, and series in your browser — **100% client-side, local-first, and ad-free**.

**[Launch IPTV Pro Web](https://jsismeiro.github.io/iptv-pro-web/) · [Privacy Policy](https://jsismeiro.github.io/iptv-pro-web/privacy.html) · [Terms of Use](https://jsismeiro.github.io/iptv-pro-web/terms.html) · [Third-Party Notices](https://jsismeiro.github.io/iptv-pro-web/third-party-notices.html)**

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/S0Z62D8Y6W)

> [!IMPORTANT]
> IPTV Pro is a **standalone media player** for sources you own or are lawfully authorized to use.
> No channels, playlists, subscriptions, or IPTV backend are included.

---

## Using the Hosted Web Version (GitHub Pages)

### Getting started

1. Open **https://jsismeiro.github.io/iptv-pro-web/** in a modern browser.
2. Go to **Playlists**.
3. Add your authorized **Xtream Codes** account or **M3U / XMLTV** playlist URL.
4. Browse Live TV, Movies, and Series right in your browser.

### Browser compatibility & playback limits

The public web release uses the **`browser-only-v1`** profile:

- Playback uses your **browser's built-in video engine**, including native HLS where supported (for example, Safari).
- H.264/AAC MP4 is the most widely supported baseline for movies and episodes.
- Optional **libmedia/FFmpeg** software-decoder binaries are **excluded** from this public release.
- Retained legacy **Mediabunny 1.66.5** (MPL-2.0) notices and matching source archive remain available through [Third-Party Notices](https://jsismeiro.github.io/iptv-pro-web/third-party-notices.html). The player does not load those compatibility assets.
- Browser codec support varies by browser and operating system. Streams that require unsupported codecs or containers (such as certain HEVC, AC-3, DTS, or non-native HLS streams) may need a native desktop, mobile, or TV build of IPTV Pro instead.

### HTTPS, Mixed Content, CORS & HTTP Range

Because the hosted app runs over **HTTPS**, browser security policies apply to all media requests:

- **Mixed content:** Browsers block plain `http://` playlists, EPG URLs, logos, and streams inside an `https://` web app. Use `https://` provider endpoints where available.
- **CORS:** Your IPTV provider must allow cross-origin browser requests (`CORS`) for playlists, manifests, segments, and keys.
- **HTTP Range:** Seeking in movies and episodes typically requires your provider to support HTTP byte-range requests.
- **Direct connections:** Browsers cannot impersonate custom desktop `User-Agent` headers or bypass provider access restrictions.

### Browser player controls

- **Live TV gestures & buttons:** Swipe up on the video to open the current channel's **EPG**, swipe up again to browse **Channels**, and swipe down to step back or dismiss. Dedicated **Guide** and **Channels** buttons are also available.
- **Fullscreen:** Click the fullscreen button directly (browsers require a user gesture). Standard document fullscreen keeps IPTV Pro's controls; on devices that only support native video fullscreen (such as some iPhone browsers), native controls temporarily replace the overlay until you exit.
- **Volume:** Volume and mute preferences are saved per browser and applied before playback starts (some mobile browsers reserve physical loudness for hardware buttons).

---

## Privacy & Local Storage

**IPTV Pro Web stores all user data 100% locally in your browser.** There is no project-operated backend, account system, advertising SDK, behavioral analytics, or cloud sync.

### Where your data is stored on Web

- **IndexedDB (Hive):** Playlists, cached channel/movie/series catalogs, profiles, favorites, watch progress/history, recent searches (up to 50 per profile), and app preferences.
- **Encryption at rest (AES-256-GCM):** Sensitive fields are encrypted before being written locally:
  - Playlist and XMLTV URLs
  - Xtream server addresses, usernames, and passwords
  - Cached channel, movie, and watch-history stream URLs
  - Optional TMDB Read Access Token and OpenSubtitles API key
  - Profile PINs are **one-way hashed** rather than stored in plaintext.
  - Non-sensitive catalog data (titles, favorites, profile names, metadata) is stored locally unencrypted.
- **Master encryption key:** Generated locally and stored separately via browser **WebCrypto + `localStorage`**. This requires a secure context (**HTTPS** or `http://localhost`) with `window.crypto.subtle`. If unavailable, the app fails closed instead of storing an unprotected fallback key.
- **Web recordings:** Buffered locally in your browser's **OPFS** (Origin Private File System, up to 16 GiB / 8 hours) or bounded in-memory Blobs (512 MiB / 2 hours), downloaded directly to your browser's **Downloads** folder, and then cleaned up.
- **Startup diagnostics:** Sanitized startup failure records are saved in `localStorage` under `iptv_pro.startup_failures`.

### What makes network requests

- **Your configured IPTV / XMLTV provider:** Your browser connects directly to the endpoints you configure to fetch playlists, guides, artwork, and media streams. Those servers receive your IP address, request metadata, requested URLs, and any embedded credentials.
- **GitHub Pages (static hosting):** Serves only the static application files. Your playlists and viewing history are **never** uploaded to GitHub. GitHub processes standard HTTP hosting logs under its own privacy statement.
- **Optional opt-in integrations** *(off by default; require your own keys)*:
  - **TMDB artwork:** When enabled in **Settings → Appearance**, sends only the content title, release year (if available), media type, language, and your token to `api.themoviedb.org` (and loads images from `image.tmdb.org`). Never sends playlist URLs, stream URLs, credentials, or viewing history.
  - **OpenSubtitles:** When used manually or enabled for automatic lookup, sends search metadata (title/series name, year, season/episode, language), your API key, or selected file ID to OpenSubtitles.

### Origin-bound storage & Backups

- Browser data and encryption keys are **scoped to your browser profile and exact origin** (`https://jsismeiro.github.io`). Clearing browser site data, using incognito/private mode, or opening the app on a different browser, domain, scheme, or port will **not** migrate your data or keys.
- **Back up your data regularly:** Go to **Settings → Data** to export a password-encrypted JSON backup (**Argon2id + AES-256-GCM**). The app does not store or recover your backup password — keep it safe and separate from the file.
- Remember that exported backups do not include recording files, recent search history, cached catalogs/images, or all app settings.

### Deleting your data

You can manage and remove data at any time using:

- **Search:** Remove individual recent searches or clear search history.
- **History / Settings → Data:** Remove individual items or clear watch history for the active profile.
- **Playlists:** Delete playlists and their cached catalogs.
- **Profiles:** Delete non-default profiles and their scoped data.
- **Browser settings:** Clear site data for `jsismeiro.github.io` (or your local server origin) to remove all local IndexedDB, `localStorage`, OPFS, and encryption keys.

### Legal & privacy pages

- [Legal information](https://jsismeiro.github.io/iptv-pro-web/legal.html)
- [Privacy Policy](https://jsismeiro.github.io/iptv-pro-web/privacy.html)
- [Terms of Use](https://jsismeiro.github.io/iptv-pro-web/terms.html)
- [Third-Party Notices](https://jsismeiro.github.io/iptv-pro-web/third-party-notices.html)

*(If you are running the extracted Web ZIP locally, those same files are available beside `index.html` as `legal.html`, `privacy.html`, `terms.html`, and `third-party-notices.html`.)*

---

## Running the Downloadable Web ZIP Locally

If you downloaded `iptv-pro-X.Y.Z-web.zip` from a GitHub Release:

1. Extract the **entire ZIP archive** to a folder.
2. Open a terminal inside the extracted folder (beside `index.html`).
3. Start a local static HTTP server:
   - **Python:**
     ```sh
     python -m http.server 8080 --bind 127.0.0.1
     ```
   - **Node.js:**
     ```sh
     npx serve . -l 8080
     ```
4. Open **http://localhost:8080/** in your browser and keep the terminal running.

> [!WARNING]
> **Do not double-click `index.html` or open it with `file://`.** Flutter Web and encrypted key storage require HTTP/HTTPS.
> Opening `http://<LAN-IP>:8080` from another device (such as a phone) cannot initialize WebCrypto secure storage — use HTTPS with a trusted certificate for remote/LAN access.

---

## Support IPTV Pro

If IPTV Pro is useful to you and you would like to support ongoing development, you can buy a coffee on Ko-fi — thank you!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/S0Z62D8Y6W)
