# Satania Archive

Static site for GitHub Pages. No build step: upload the files as they are.

## Files

- `index.html`, `css/`, `js/`, `fonts/` — the site
- `meditations.json` — the catalog. Add new entries to the end so numbers and thumbnail names stay stable
- `webarchive.json` — Internet Archive links per meditation: `id`, `title`, `url` (video) and `audio` (mp3). Entries without a video link play through Google Drive; entries without an `audio` link play the video even in Audio mode
- `durations.json` — optional lengths in seconds, keyed by id (shared by video and audio)
- `assets/` — logo, banner and `thumbs/001.webp`, `002.webp`, … (number = position in `meditations.json`)
- `manifest.webmanifest`, `sw.js` — home screen install and offline shell

## Playback modes

Two settings work together (Settings, or the **Source** button under the player, which acts as "Play as"):

- **Playback**: Video or Audio only (`mode` in the saved preferences)
- **Video source**: Internet Archive or Google Drive (`source`)

Audio exists on the Internet Archive only, so the two never contradict each other (`js/store.js`): choosing Audio only switches the source to Internet Archive, and choosing Google Drive switches Playback to Video. Changing the mode from the player carries the current position over without any notice. Saved positions, favorites and history are shared by both modes. If a meditation has no `audio` link, it plays as video for that track and the saved mode stays as it was.

## Player

The video controls are drawn on top of the video (`js/controls.js`, `js/seekbar.js`, `js/player.js`, `css/player.css`), so they stay in full screen too. Share, download, favorite, autoplay and source live under the video. Google Drive playback is an iframe, so it keeps Google's own controls.

Audio uses its own `<audio>` element and the same controls, queue, sleep timer, speed, lock screen controls and keyboard shortcuts as video; full screen and pop-out are video only. The cover animation lives in `css/audio.css`.

## Animations

`js/motion.js` animates opening/closing the player card and flying it to the mini bar and back (the video travels along its real path). The settings dialog animates in pure CSS (`css/base.css`). The audio cover (breathing glow and rings) animates only while playing. All of it is off in **Calm mode** (`html.calm`) and with the system "reduce motion" setting.

## Adding a meditation

1. Append an entry to `meditations.json`.
2. Append its entry to `webarchive.json` with both links:

       { "id": "…", "title": "…", "url": "https://archive.org/download/…mp4", "audio": "https://archive.org/download/…mp3" }

3. Add `assets/thumbs/NNN.webp` (used as the cover in Audio mode too).
4. Run `node tools/check-catalog.mjs` to catch typos before uploading.
5. Optionally refresh durations (below).

## Durations

Needs Node 18+ and `ffprobe` (part of ffmpeg) on your computer:

    node tools/measure-durations.mjs

It fills `durations.json` for meditations that are not listed yet (it reads the mp3 when there is one, which is lighter). Commit the result.

## Checking the lists

    node tools/check-catalog.mjs

Needs Node 18+. It checks that ids are unique, every meditation has a video and an audio link, every id in `webarchive.json` exists in `meditations.json`, and every thumbnail is present. It exits with an error only for real problems; missing audio, thumbnails or durations are listed as warnings.

## Local preview

    python3 -m http.server 8000

Open http://localhost:8000. The service worker only runs on `localhost` and HTTPS.

## After changing site files

Edit `VERSION` at the top of `sw.js` (for example `sa-v2`) so installed copies refresh.
