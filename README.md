# Video Log

Dated video entries.

## Structure

```
videos/
  YYYY-MM-DD-short-title.mp4
```

## Adding an entry

```bash
cp ~/path/to/clip.mp4 videos/2026-12-20-first-entry.mp4
git add videos/
git commit -m "Add 2026-12-20 entry"
git push
```

## Limits

- GitHub rejects any single file over **100 MB** (warns above 50 MB).
- Compress before adding if needed, e.g.:
  `ffmpeg -i in.mov -vcodec libx264 -crf 28 -preset slow -acodec aac out.mp4`
- Videos under ~10 MB play inline when viewed on GitHub; larger ones download.
