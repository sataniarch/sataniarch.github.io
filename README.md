# Satania Archive

**The Light and The Darkness**

Watch or listen to the meditations of the Satania Archive in your browser, on any device.

**[▶ Open the website](https://sataniarch.github.io/)** · **[📺 Android TV app](https://github.com/sataniarch/satania-tv/releases/latest)**

---

## What is this?

Satania Archive is a free website that gives you the whole collection of Satania's meditations, mantras and chants in one place. Pick one, press play, and watch it as a video or just listen to it, for example before sleep.

All recordings are streamed from the [Internet Archive](https://archive.org/details/satania_archive), with Google Drive as a fallback for the few that are not there yet. The website has no account, no ads and no tracking. Your favorites and your place in each meditation stay in your own browser.

## What you can do

- **Browse everything.** Archive lists every meditation. Playlists group them by entity, practice and theme.
- **Video or audio.** Switch at any time. Audio only is lighter on data and suits listening in the background.
- **Pick up where you stopped.** Every meditation remembers its position.
- **Favorites and history.** Mark meditations with the heart and find them again in Library.
- **Search and sort.** Find a meditation by title, or sort by archive order, newest first or A–Z.
- **Sleep timer.** Stop after a set time or at the end of the meditation.
- **Your speed.** Change the playback speed to suit you.
- **After a meditation ends.** Play the next one, repeat this one, or stop.
- **Lock screen controls.** Play, pause and skip from your phone's lock screen or notification area.
- **Pop-out player and full screen.** Keep listening while you do something else.
- **Share and download.** Share any meditation, or download the file to keep.
- **Install it.** Add the website to your home screen and it opens like an app.
- **Gentle on old devices.** Calm mode turns off animations and glow effects.

## Android TV app

Prefer the big screen? **Satania Archive for Android TV** is a free app for Android TV, Google TV and Android TV boxes, controlled with nothing but the remote.

**[⬇ Download the latest version](https://github.com/sataniarch/satania-tv/releases/latest)** (look for `satania-archive-tv.apk`). Installation steps are in the [app repository](https://github.com/sataniarch/satania-tv).

## Keyboard shortcuts

| Key | What it does |
|---|---|
| Space / K | Play or pause |
| ← → / J L | Back or forward 10 seconds |
| 0 – 9 | Jump to 0 – 90 % |
| Shift + ← → | Previous or next meditation |
| ↑ ↓ | Volume |
| M | Mute |
| F / double-click | Full screen (video) |
| Esc | Leave full screen, then minimize |

---

## About

*The same notes you see on the About page of the website.*

**Satania Archive** is an independent, fan-run collection of Satania's meditations — voice, breath, and silence, addressed at once to the light and to the darkness within. We do not create these recordings. We preserve them.

The archive is maintained by anonymous keepers from the community. We are not affiliated with the original creator and do not speak on their behalf — we simply guard what could have been lost.

> An archive of Satania's meditations. The original channel has been blocked by YouTube. We preserve the legacy. Ave Satanas!

## Our other resources

| Where | Link |
|---|---|
| YouTube | https://www.youtube.com/@The_Satania_Archive/ |
| Telegram | https://t.me/The_Satania_Archive |
| Rumble | https://rumble.com/c/c-7938906 |
| Telegram Archive | https://t.me/The_Satania_Archive_Meditations |
| Internet Archive | https://archive.org/details/satania_archive |
| GitHub | https://github.com/sataniarch |
| Proton Email | thesatania@proton.me |

---

<details>
<summary><b>For developers</b></summary>

The website is plain HTML, CSS and JavaScript (ES modules) with no build step. It is hosted on GitHub Pages and works offline after the first visit thanks to a service worker.

```
index.html              the page and its markup
css/                    styles for the site, the player and the audio view
js/                     the interface (ES modules)
fonts/                  self-hosted fonts
assets/                 logo, banner, icons and thumbnails
meditations.json        the catalog: id, title and playlists
webarchive.json         Internet Archive video and audio links
durations.json          lengths of the recordings
sw.js                   service worker (offline shell)
manifest.webmanifest    install-as-app settings
tools/                  catalog check and duration measuring scripts
```

**Run it locally**
```
python3 -m http.server 8000
```
Then open http://localhost:8000/ in your browser. The service worker is only registered on `localhost` and `https`.

**Check the catalog**
```
node tools/check-catalog.mjs
```
Looks for duplicate or missing ids, broken Internet Archive links, missing thumbnails and meditations without a duration.

**Measure durations**
```
node tools/measure-durations.mjs
```
Fills `durations.json` for new meditations. Needs `ffprobe` (part of FFmpeg).

**Catalog rules**
Thumbnails are `assets/thumbs/NNN.webp`, where NNN is the position in `meditations.json`, so the order must never change: only add new entries at the end. A meditation without an entry in `webarchive.json` plays through Google Drive only.

**Releasing a change**
Raise `VERSION` in `sw.js` when the files in its `SHELL` list change, so that visitors get the new version.

**Credits**
Fonts Forum, EB Garamond and JetBrains Mono are used under the SIL Open Font License.

</details>

---

## License

Satania Archive is free software under the **GNU General Public License v3.0 or later** (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). In short: you may use, study, change and share the website, but everyone who passes it on, or passes on a version based on it, must give the same freedoms to others. That means publishing the source code under the same license and crediting Satania Archive as the original author.

1. **What the license covers.** Only the code of the website. The meditations and other recordings are not ours: we do not create them, they belong to their owners and are streamed from the Internet Archive and Google Drive. The fonts and other third-party parts keep their own licenses, listed in [NOTICE](NOTICE).
2. **Name and logo.** The name "Satania Archive" and the logo are not licensed. A version made by someone else must use a different name and logo and must not pass itself off as the official website. You may say that it is based on this project.
3. **Making your own version.** Whether you use the Fork button or copy the code, keep the `LICENSE` and `NOTICE` files, mark your changes, and publish your source code under the same license. If your website has an About page, add the line: *Based on Satania Archive by Satania Archive, https://github.com/sataniarch/sataniarch.github.io*.

Questions, permissions and anything else about the project: **thesatania@proton.me**

---

Maintained by Satania Archive
