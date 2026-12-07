---
name: youtube
description: Searches YouTube, reads what is said in a video, and looks at its frames, with yt-dlp. Use when the user mentions YouTube or a video link, or when a talk or video is the primary source for a claim.
---
`yt-dlp` reads YouTube without an API key. Write what it downloads into a new directory.

- Search, most relevant first: `yt-dlp "ytsearch10:<query>" --flat-playlist --print "%(id)s %(title)s"`. `ytsearchdate10:` lists the newest first instead.
- A channel's latest videos: `yt-dlp "https://www.youtube.com/@<handle>/videos" --flat-playlist --playlist-end 20 --print "%(id)s %(title)s"`
- A video's details, to judge it before reading it: `yt-dlp --skip-download --print "%(title)s | %(channel)s | %(upload_date)s | %(duration_string)s" --print description "<url>"`. `--print "%(chapters)j"` gives its chapters with their start times, as JSON.
- What is said, as subtitles with timings: `yt-dlp --list-subs --skip-download "<url>"` lists them. Take the uploader's own under "Available subtitles" with `--write-subs --sub-langs <lang>`, or else YouTube's automatic ones in the language spoken with `--write-auto-subs --sub-langs <lang>-orig`, as in `yt-dlp --skip-download --write-auto-subs --sub-langs en-orig --sub-format vtt -o "<dir>/%(id)s" "<url>"`, then read or search the `.vtt` file it writes. An automatic track without `-orig` is a machine translation, which YouTube often refuses with HTTP 429, and automatic subtitles repeat each line as it scrolls.
- What is on screen, like a slide or code: download a few seconds of the picture alone, at up to 720p, where slide text is still legible, with `yt-dlp -f "bv[height<=720][ext=mp4]" --download-sections "*<start>-<end>" -o "<dir>/clip.%(ext)s" "<url>"`, with times like `12:30`, take one frame every 5 seconds with `ffmpeg -i <dir>/clip.mp4 -vf fps=1/5 <dir>/frame-%02d.png`, and look at the frames with Read.

Cite a claim with the link at the second it is said: `https://www.youtube.com/watch?v=<id>&t=<seconds>`.

<!-- Prevents citing a talk through a third-party transcript site when the video itself is reachable -->
