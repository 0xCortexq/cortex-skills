---
name: x-hooks
description: Writes scroll-stopping first lines (hooks) for X/Twitter posts and quote posts, especially in the AI / coding agents / gaming niche. Use when the user asks for a hook, a better hook, a first line people want to click, or a shocked/reaction opener for a quote or video post.
license: MIT
---

# X hooks

The hook is the first line (max ~12 words) plus, if needed, a short second line. On X the first 8 words decide whether people stop. This skill turns a video and/or source article into 12 candidate hooks, scores them, and returns the top 3 as full posts.

Read `references/hook_patterns.md` first: the patterns with the view ranges they reached in the niche. Match a pattern from it; never invent a new style blind.

## Inputs to collect first
1. What is literally on screen (labels, numbers, HUD text, objects). Write it as a list. Only these facts may be claimed.
2. The quoted article's usable numbers and quotes (attribute them: "the article below").
3. The tone the user asked for (shocked, calm, contrarian...).
4. What is unknown (prompt, maker, cost, time). Hooks must not claim any of it.

## The 7 patterns (use 4+ across the 12 candidates)
1. **Versus**: `A vs B` or `A vs B vs C` in 3–7 words, then one stake line. Best for side-by-side video.
2. **Compression**: old big number vs new small number, or an impossible device + three short fragments.
3. **Test setup**: model + exact ask + constraint. Third person or "here is" unless it really was your own test.
4. **Someone built this**: 3–4 word reaction, then a plain description on line 2.
5. **Strange story**: "Ok." + genre comparison + a concrete scene. Only for real stories.
6. **News conflict**: big name + "just" + verb + second big name.
7. **Shock reaction**: clean shock on line 1, the concrete "what" on line 2.

## Rules for a hook that makes people click
- Learn only from posts with 100K+ views in your niche. Keep your own swipe file of them.
- Put the model, product or game name inside line 1. Recognisable names beat descriptions.
- For a video quote: line 1 is a reaction or a versus, max 10 words. The text frames the video, it doesn't describe it.
- One surprise per hook: a contradiction (weakest model, best result), a gap (decades vs hours), or a visible detail nobody expects.
- Concrete nouns from the screen beat adjectives ("combo counters and traffic AI" > "amazing features").
- Leave the payoff in the video: the hook points at it ("Watch the middle one"), never explains it fully.
- 6–12 words in line 1. Line 2 optional, max 10 words.
- Clean shock words are fine: "This is crazy...", "Ok.", "I had to watch this twice.", "Someone really built this." No profanity, no CAPS words, no emojis, no hashtags, links or @mentions.
- No invented facts, no first-person money stories, no claims about prompts/cost/time the video doesn't show.
- Avoid AI tells: "it's not X, it's Y", "no X, no Y", colon reveals, em dashes, "thoughts?", "game-changer".
- Avoid worn viral templates once everyone copies them; they underperform fast.

## Process
1. Write 12 hooks: at least 4 patterns, each labelled with its pattern number.
2. Score each 1–10 on: stop power (would a 22-year-old AI-curious gamer stop?), clarity in 2 seconds, honesty (every word provable), reply pull. Total /40.
3. Top 3 → build each into a full post: hook, 1–3 lines of what is on screen, the article's stake with attribution, an easy choice question that names the options.
4. Run critics on the top 3 full posts (see the `x-quote-post` skill, step 4). Apply only fixes that keep claims provable.
5. Show the user the top 3 with scores and a recommendation. Nothing gets posted without the user's yes.

## Save
Write candidates and scores to `<working folder>/<name>_hooks.md`. After a post has run 24 h, add its views to `references/hook_patterns.md` under the pattern used, so the library learns from your own results.
