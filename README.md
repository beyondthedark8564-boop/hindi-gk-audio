# Blind Tech Hub - Hindi GK Audio Library

A collection of 70 Hindi general-knowledge topics plus an introduction, narrated with Microsoft Edge TTS hi-IN-SwaraNeural (Swara). The original MP3 files are included without re-encoding.

## Layout

- `audio/` contains the 71 MP3 tracks, `Contents.txt`, and `index.json`.
- `audio/index.json` lists each title, filename, duration in seconds, and raw download URL.

To play a track, open its MP3 in a browser. To fetch a track in an app or extension, use the `url` field in the manifest.

Fetch the manifest:

```sh
curl -L -o index.json https://raw.githubusercontent.com/beyondthedark8564-boop/hindi-gk-audio/main/audio/index.json
```
