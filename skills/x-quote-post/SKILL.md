---
name: x-quote-post
description: Workflow for quote-posting popular X articles or posts with a short video: picking the article, writing an honest quote, running parallel critics, drafting in X, and post-publish checks. Use when the user asks to find an article to quote, write or fix a quote post, run critics or an editor on a draft, or prepare a quote post in X.
license: MIT
---

# X quote-post workflow

Quote a popular X article or post about your niche (AI agents, coding models, 3D, motion...) with a short 4:5 video and a sharp, honest take. Keep a running log file (e.g. `QUOTE_LOG.md` in your working folder) of what was quoted and published; read it first, update it after every publish.

## Ground rules

- Publish only after the user explicitly says so. Preparing a draft is fine; clicking Post is not, until then.
- Before publishing, run critics in parallel and apply their fixes.
- Honesty: only facts visible in the video or written in the quoted article. No invented numbers. No made-up first-person stories ("I did", "made me $10k").
- Hook in the first line, plain words, no jargon (see the `x-hooks` skill). End with a question that is easy to answer.
- No links in the post text.
- Quote only popular, fresh articles: 100K+ views, ideally under a week old. Check the author's `/articles` tab for exact views and date. Never quote the same article twice (check the log).
- Use only video you have the rights to.
- After publishing, check the profile again after a few minutes (posts can appear late). Never re-post because a post is slow to show up.

## 1. Pick the article

- Scroll the home feed; collect AI posts with their view counts.
- For each candidate author open `x.com/<user>/articles` and read views, likes, bookmarks, date.
- Match the article to what the video actually shows. Note numbered steps or quotes in the article you can cite.

## 2. Prepare the video

Format the clip to 4:5 (1080x1350) with a readable header band. The `x-video-format` skill has the full ffmpeg recipe. Watch for real client or company names on screen; flag them to the user, do not decide alone how to hide them.

## 3. Write the quote

What performs in this niche: a specific first line with a number or a stake; one concrete task; a short `>` list of what is visible; stakes (money/time) from the article; one twist; a choice question.

Accuracy traps critics catch every time:
- "no human touched it", "none of them is a person": not provable from a clip.
- Paraphrasing an article's rhetorical number as a fact ("used to cost $1M"): quote it and attribute it ("per the article: ...").
- Mixing the video's system with the article's (22 agents on screen vs 7 in the guide): add a bridge line.
- "X runs it": a guide is instructions, not a report of results.
- Jargon in the question: name the options inside the question.
- AI tells: "it's not X, it's Y", negation lists, colon reveals, em dashes, engagement bait like "thoughts?".

X ranking notes: the first 8 words carry the hook; name the topic in the first 10 words; video should run well past ~8 s; stay around ~30 minutes after posting to answer replies; space original posts ~60 minutes apart.

Save every version as `<name>_quote_vN.txt` next to the video with a header line (article URL, views, video file).

## 4. Critics and editor

Run three critics in parallel with the Agent tool (a fast model, no tools), each given the full facts (article lines, what is on screen, the header text, the rules) and the draft:
1. **Domain expert** (agent builder, media buyer... depending on topic): accuracy, overclaims, what pros would dunk on.
2. **X growth strategist**: hook score 1–10, drop-off points, reply potential.
3. **Ordinary viewers** (small business owner, 22-year-old AI-curious, hype-tired marketer): stop or scroll, confusing words, their exact reply.

Ask for max 4–5 ranked issues with exact replacement lines and a verdict. Apply fixes yourself; reject suggestions that add claims the video does not show. For a stronger hook, run an "editor" agent (strongest model) for 8 angles + top 3 + full post.

## 5. Draft in X

1. Open the article from the author's profile or the feed.
2. Repost button → Quote.
3. Attach the video, wait until the upload finishes.
4. Enter the text. To replace a draft: select all, delete, re-enter.
5. Check that the text, the finished upload and the quoted card are all there. Show the user a screenshot.
6. Stop. Wait for the user's go-ahead.

## 6. Publish and after

- Click Post; confirm the toast or the quote count change.
- Open the profile, find the new post, check video + quoted card; re-check after a few minutes.
- Update the log: what was published, what is waiting, which files.
- Replies to comments: draft 2–3 options; send only when the user approves.
