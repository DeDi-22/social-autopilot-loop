# Social Autopilot Loop

A human-approved feedback loop for short-form social content: research trends, create original posts, publish, measure results, and use those results to improve the next batch.

It is designed for AI agents and creators who want automation without spam, copied content, fake engagement, or publishing without review.

## The loop

1. **Research** — Find current formats and hooks in a chosen niche. Record sources and dates; never present unverified trends as facts.
2. **Ideate** — Draft 3–5 concepts, each with a hook, format, platform, and one hypothesis to test.
3. **Create** — Write the script, media, captions, and subtitles for each platform instead of posting identical copies everywhere.
4. **Approve** — A human reviews the exact text and media before anything is published.
5. **Publish** — Publish one channel at a time and record the live link, time, and hypothesis.
6. **Measure** — After 24 hours and 7 days, record views, retention when available, likes, comments, shares, saves, and followers gained.
7. **Learn** — Compare results with the account's own median, keep winning patterns, retire weak ones, and start the next batch from those learnings.

## Examples

### Example 1 — A 7-day mini-series test

Goal: find out whether a "mysteries of history" series holds attention
better than a "human body facts" series, without guessing.

1. Research: note 5 recent high-retention formats per niche, with
   sources and dates.
2. Ideate: draft one episode per series, same duration (about 60s),
   same caption structure, one hypothesis each.
3. Approve: the account owner reviews script, voiceover and cover.
4. Publish: one episode per day, alternating series.
5. Measure: at 24 hours and 7 days, record views, average watch
   time, shares, saves and new followers in `templates/post-log.md`.
6. Learn: compare each episode with the account median, not with the
   best video. Promote the series that wins on retention, retire the
   other, and write the conclusion in `templates/learnings.md`.

### Example 2 — Testing one variable: the hook

Same series, same format, same duration. Only the first 3 seconds
change: a counterintuitive question in variant A, a surprising claim
in variant B. Publish at least 4 episodes per variant before drawing
any conclusion, and decide on the median average watch time, not on
a single viral outlier.

### Example 3 — What the loop refuses to do

- Copy another creator's video, script or captions.
- Publish without the account owner's approval of the exact post.
- Buy followers, likes or comments, or use engagement bait.
- Promise virality or income. In some countries views do not pay at
  all; the loop reports verified numbers and says so.

## Principles

- Original content only: learn from a format, do not copy another creator's work.
- Human approval before publication, unless the account owner grants a narrow, explicit standing permission.
- No fake accounts, spam, engagement bait, false reviews, or deceptive practices.
- No credentials in prompts, files, or chat. Use official account-connection flows.
- Change one variable at a time — hook, format, or posting time — so results are interpretable.
- Report verified numbers only. No promises of virality or income.

## Files

- `SKILL.md` — agent-ready instructions for running the loop.
- `templates/post-log.md` — log for published posts and hypotheses.
- `templates/learnings.md` — running record of what worked and what did not.

## Status

Early-stage project. Feedback, issues, and pull requests are welcome.

## License

MIT — see `LICENSE`.
