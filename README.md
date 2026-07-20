# YouTube Playlist Downloader

A simple CLI tool to download an entire YouTube playlist using [yt-dlp](https://github.com/yt-dlp/yt-dlp).

## Setup

```bash
pip install -r requirements.txt
```

You'll also need **ffmpeg** installed (required for merging video+audio and for audio extraction):

- macOS: `brew install ffmpeg`
- Ubuntu/Debian: `sudo apt install ffmpeg`
- Windows: download from https://ffmpeg.org/download.html and add to PATH

## Usage

```bash
python download_playlist.py "https://www.youtube.com/playlist?list=PLLsDnFTg3QAXAZqtxAIYkN53Q9QC2_hIg"
```

### Options

| Flag | Description |
|---|---|
| `--output DIR`, `-o DIR` | Output folder (default: `./downloads`) |
| `--audio-only` | Extract audio only, saved as MP3 |
| `--quality {best,1080p,720p,480p}` | Max video resolution (default: `best`) |
| `--no-archive` | Disable skip-already-downloaded tracking |

### Examples

Download full playlist at best quality:
```bash
python download_playlist.py "https://www.youtube.com/playlist?list=XXXX"
```

Audio only (e.g. for a music playlist):
```bash
python download_playlist.py "https://www.youtube.com/playlist?list=XXXX" --audio-only
```

Capped at 720p, custom folder:
```bash
python download_playlist.py "https://www.youtube.com/playlist?list=XXXX" --output ./my_videos --quality 720p
```

## Notes

- Files are numbered by playlist position, e.g. `001 - Video Title.mp4`.
- Reruns automatically skip videos already downloaded (tracked in `downloaded.txt` in the output folder), so you can safely re-run to pick up new playlist additions.
- Private, deleted, or region-blocked videos are skipped automatically rather than stopping the whole run.
- Only download content you have the right to download — respect YouTube's Terms of Service and copyright law. This tool is intended for personal use, backups of your own content, or otherwise permitted downloads.
"# youtube_playlist_downloader" 
