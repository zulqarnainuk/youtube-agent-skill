# YouTube agent skills (cloud setup)

The twelve `yt-*` skills live in `.claude/skills/` so they load automatically in any Claude Code session on this repo, including cloud sessions. `skills/` is the untouched upstream copy; edit `.claude/skills/`.

Your voice, channel and notes are saved **in the repo** under `.claude/youtube/` (`voice.md`, `channel.md`, `retention-notes.md`, `plan.md`, `stats/`). Commit and push them so they survive the cloud container. Nothing is written to `~`.

## What works in the cloud

Work in a plain cloud session (python3 only): yt-script, yt-hook, yt-title, yt-human, yt-seo, yt-ideas (paste or commit a `videos.tsv`), yt-plan (once `channel.md` exists, plus retention notes if any).

Need extra tooling:
- **yt-thumb, yt-shorts**: need ffmpeg and a video file in the repo or container (ffmpeg is preinstalled in the default cloud image; verify with `ffmpeg -version`). Captions and thumbnail text render with headless Chrome/Chromium, or ffmpeg's subtitles filter. Large videos must be fetched into the container (allowed hosts only) and the outputs committed or downloaded.
- **yt-retention, yt-reply, yt-stats**: drive YouTube Studio through the Claude in Chrome extension, a signed-in browser on a device. They do not work in a cloud-only session. Workaround: export the retention curve, comments or analytics from Studio, commit them to the repo, and run the bundled scripts (`retention.py drops curve.txt`) or ask Claude to work from the files.
