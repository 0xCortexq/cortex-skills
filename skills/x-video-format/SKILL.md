---
name: x-video-format
description: Formats a short clip for an X/Twitter post with ffmpeg - 4:5 (1080x1350) layout with a dark header band and title text, light grade, watermark-free crop, size under upload limits, and a timestamped contact sheet to verify before posting. Use when the user wants a video reframed or titled for X, a header band added, or an ffmpeg filter graph that keeps breaking on escaping.
license: MIT
---

# X video format (ffmpeg, 4:5 with header band)

Needs ffmpeg 6+ built with libx264 and drawtext (`ffmpeg -filters | grep drawtext`). Set `FFMPEG` to your binary if it is not on PATH. Always keep the source untouched (`src_<name>.mp4`) and write to a new file.

## 1. Inspect
- `ffmpeg -i src.mp4` for size, duration, fps, audio.
- Contact sheet: `ffmpeg -i src.mp4 -vf "fps=1/2,scale=300:-1,tile=4x3" -frames:v 1 sheet.png`
- Pull a few full-res frames to read on-screen text: `ffmpeg -ss 5 -i src.mp4 -frames:v 1 f05.png`

## 2. Clean the frame
- Remove someone else's CTA bars or watermarks by cropping. Find the exact y-range on a full-res frame first.
- Look for real client or company names on screen. Flag them to the user; don't decide alone how to hide them.

## 3. Layout that reads on a phone
- Canvas 1080x1350.
- Header band 300 px, color `0x121212`.
- Title line: bold sans, 72 px, white. Second line: 72 px accent (e.g. orange `0xFF7A1A`). Subline: semibold 34 px, 75% white.
- Video below the band, scaled/cropped to 1080x1050.
- Optional handle bottom-right (`@yourhandle`) on a semi-transparent box.
- Text placed directly over a bright screen recording is unreadable. Always use the band.

## 4. Light finish
- Small zoom-crop to drop letterboxing, `eq=contrast=1.06:saturation=1.1`, light `unsharp`, soft `vignette`.
- Optional trim of dead frames at the start; optional small speed-up (`setpts` + `atempo` together so audio stays in sync).
- `-map_metadata -1` to drop the source's metadata.

## 5. Filter graph without escaping pain
- Write the graph to a file and pass `-filter_complex_script graph.txt` (on ffmpeg 7+ also `-/filter_complex graph.txt`).
- Put text in files and use `drawtext=textfile=title.txt` instead of inline `text=`.
- Inside expressions escape commas as `\,` (e.g. `enable=between(t\,10.6\,13.5)`). Don't rely on quotes there.
- On Windows give font paths as `fontfile=C\\:/Windows/Fonts/segoeuib.ttf` (escaped colon, forward slashes).

Example `graph.txt` (fonts are placeholders, use any bold sans you have):

```
[0:v]crop=iw*0.96:ih*0.96,scale=1080:1050:force_original_aspect_ratio=increase,crop=1080:1050,
eq=contrast=1.06:saturation=1.1,unsharp=5:5:0.4,vignette=PI/6[vid];
color=c=0x121212:s=1080x1350:d=600[bg];
[bg][vid]overlay=0:300:shortest=1,
drawtext=fontfile=<BOLD_FONT>:textfile=title.txt:fontsize=72:fontcolor=white:x=(w-tw)/2:y=50,
drawtext=fontfile=<BOLD_FONT>:textfile=line2.txt:fontsize=72:fontcolor=0xFF7A1A:x=(w-tw)/2:y=135,
drawtext=fontfile=<SEMIBOLD_FONT>:textfile=sub.txt:fontsize=34:fontcolor=white@0.75:x=(w-tw)/2:y=235[out]
```

## 6. Encode
```
ffmpeg -i src.mp4 -filter_complex_script graph.txt -map "[out]" -map 0:a? \
  -c:v libx264 -preset slow -crf 21 -maxrate 3200k -bufsize 6400k -pix_fmt yuv420p \
  -c:a aac -b:a 160k -map_metadata -1 -movflags +faststart out_4x5.mp4
```
Some browser upload tools cap a file at ~10 MB; raise `-crf` or lower `-maxrate` if you're over.

## 7. Verify before posting
Timestamped contact sheet so you can check every text overlay at the right moment:
```
ffmpeg -i out_4x5.mp4 -vf "fps=1,scale=270:-1,drawtext=text='%{pts\:flt}':fontsize=20:fontcolor=yellow:x=5:y=5,tile=5x4" -frames:v 1 check.png
```
Look at it before uploading. Check duration, size and that audio is present with `ffprobe`.
