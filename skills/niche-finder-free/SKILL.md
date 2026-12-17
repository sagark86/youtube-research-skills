---
name: niche-finder-free
description: Use when the user wants new YouTube or Shorts niche ideas, or faceless channel ideas, ranked by opportunity, without paying for TubeLab. Requires the free YouTube Data API MCP.
license: MIT
metadata:
  version: "1.0"
  requires: youtube-data-api
---

# Niche Finder (free)

## Overview

The product is new channel ideas, not a list of channels that exist. Find small channels whose recent videos reach far more people than they have subscribers, then bend what works: twist a format, merge two formats, or carry a format to an audience where it is missing. Runs on the free YouTube Data API, so it starts from keyword seeds rather than a database of breakout channels. Shorts and long videos are judged separately.

**Without TubeLab:** no search by channel size, age or views per subscriber, and no revenue, audience or AI flags. Candidates come from keyword seeds and are filtered after reading, so the sample is smaller.

## Workflow

1. Clarify scope only if needed. Defaults: format "Shorts" if the user makes Shorts, else long-form; language English; window the last 3 months. If the user names no topic, use six broad faceless seeds: "explained", "history of", "facts about", "story of", "how it works", "top 10".
2. Run six to eight video searches, one per seed, 50 results each, sorted by views over the window. For Shorts, set the duration to short and add "shorts" to the query; for long-form, use medium. That is 600 to 800 units.
3. Read every returned video and every channel behind them, in batches. Keep Shorts at 3 minutes or less, or long videos over 4 minutes, as the format demands. Drop channels under 1,000 or over 500,000 subscribers.
4. Work out views per subscriber for each video. Keep channels with at least one video above 2, and prefer channels with two or more. Note each channel's age from its creation date; channels under two years old that already win are the strongest signal.
5. Fetch and view the thumbnails of the best 15 videos, and say if one fails. Read one transcript per top channel, which is free, to see the format.
6. Turn the best channels into ideas with the three moves in the Overview. For each idea, name one way it could earn beyond AdSense, judged from the topic, and label it a guess.
7. Rank the best 10 by opportunity, audience value, money and originality. Check the top 3 with one more search each, sorted by relevance, and count how many of the 50 results closely match the idea. Many big channels on the same idea means it is crowded; rank it lower.

## Output Format

```markdown
# 🧩 Niche Ideas (free API): {topic or "open discovery"} · {Shorts or long-form}

- **Best idea:** {one sentence}
- **Sample:** {n} videos from {n} channels, {n} searches, {window}
- **Quota used:** about {n} of 10,000 daily units

## 🏆 Ranking
Scores are judgment calls: High, Medium or Low.

| # | Idea | Opportunity | Audience value | Money | Originality |
|---|---|---|---|---|---|

## 💡 Ideas

### 1. {Idea}

[![]({parent video thumbnail})]({video url})

- **What it is:** {one sentence on the idea and its audience}
- **Bent from:** [{channel}]({url}), {subscribers}, started {year}, {the move, in a few words}
- **Proof:** [{title}]({video url}) · {views} · {views per subscriber}x subscribers · {date}
- **Also working:** [{title}]({video url}) · {views} · {ratio}x · {channel}
- **Earns beyond AdSense (guess):** {one sentence}
- **Crowding check:** {top 3 only: how many of 50 results match, with the closest one linked}
- **First title:** "{title}"
```

- Length: about 1,500 words. Ten ideas, best first.
- Language: plain words and short, complete sentences.
- Bullets: one fact each, under 25 words, except verbatim titles.
- If it runs long, cut whole ideas. Never cut proof.
- Links: build every link from IDs in the data. Never guess one.
- Thumbnails: the 320px `mqdefault.jpg` image, on its own line under the heading, linked to the video.

## Common Pitfalls

- Do not rank by raw views. Big channels win every search; views per subscriber shows a format beating its size.
- Do not trust a ratio from a channel with almost no subscribers, or huge views with almost no likes, which are often paid.
- Do not mix Shorts and long videos in one ranking. Shorts get far more views per subscriber.
- Do not page a search to 500 results. It burns a tenth of the daily quota in one call.
- Do not suggest reupload, compilation or AI filler niches without warning that YouTube often demonetizes them.
