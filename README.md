# cortex-skills

Claude Code skills we use to make AI / coding-agent content for X. Free to use, MIT licensed.

| Skill | What it does |
|---|---|
| [`x-hooks`](skills/x-hooks) | Writes 12 hook candidates for an X post from 7 proven patterns, scores them, returns the top 3 as full posts. |
| [`x-quote-post`](skills/x-quote-post) | End-to-end quote-post workflow: pick a popular article, write an honest quote, run 3 parallel critics, draft, post, check. |
| [`x-video-format`](skills/x-video-format) | ffmpeg recipe for a 4:5 (1080x1350) clip with a readable header band, light grade and a contact sheet to verify before posting. |

## Install

Copy a skill folder into your Claude Code skills directory:

```bash
git clone https://github.com/0xCortexq/cortex-skills
cp -r cortex-skills/skills/x-hooks ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
Copy-Item -Recurse cortex-skills\skills\x-hooks $HOME\.claude\skills\
```

Restart Claude Code (or start a new session) and the skill shows up. Ask for "a hook for this clip" or "a quote post for this article" and it triggers on its own.

`x-video-format` needs [ffmpeg](https://ffmpeg.org/) 6+ with libx264 and drawtext.

## Notes

- The skills never post on their own: every publish waits for your explicit yes.
- Honesty rules are built in: claims must be visible in the video or written in the source article.

## License

MIT, see [LICENSE](LICENSE).
