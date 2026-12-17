---
name: outlier-finder-free
description: Use when the user wants the videos or Shorts beating their channel's size in a YouTube topic right now, and the patterns behind them, without TubeLab. Requires the free YouTube Data API MCP.
license: MIT
metadata:
  version: "1.0"
  requires: youtube-data-api
---

# Outlier Finder (free)

## Overview

A dated list of what is winning in a topic right now, and why. A video that reaches many times more people than its channel has subscribers says more than a big view count. A pattern needs three winners from different channels. The winners feed video ideas and scripts.

**Without TubeLab:** no outlier index, so outliers are found by reading a sample of top videos and computing ratios. Small winners that rank low in search can be missed.

## Workflow

1. Clarify scope only if needed. Defaults: the last month, English, and the format the user makes. If the user gives a channel, its topic is the topic.
2. Run three searches, 50 results each, sorted by views over the window, from three phrasings of the topic. For Shorts, set the duration to short and add "shorts" to the query. That is 300 units. If fewer than 10 winners turn up, widen to the last 3 months and say so.
3. Read all returned videos and their channels in batches. Keep only the right format: 3 minutes or less for Shorts, over 4 minutes for long videos.
4. A winner has views per subscriber above 2, a channel with at least 1,000 subscribers, and likes that look normal for its views. Rank by views per subscriber, then by views per day. Keep at most 2 winners per channel.
5. For the top 10, fetch and view the thumbnail and quote the opening of the transcript word for word. If there is no transcript, give no hook.
6. Work out the patterns: topics, title formulas with bracketed slots, how hooks open, and what the thumbnails share. Each pattern names the winners that show it.
7. End with six video ideas, each with a title and an opening line.

## Output Format

```markdown
# 🎯 Outliers (free API): {topic} · {Shorts or long-form} · {date}

- **Top finding:** {one sentence, with numbers}
- **Sample:** {n} videos read, {n} winners, {window}
- **Quota used:** about {n} of 10,000 daily units

## 🔥 Winners

### 1. [{title}]({video url})

[![]({thumbnail})]({video url})

- **Proof:** [{channel}]({channel url}) · {subscribers} subscribers · {views} views · {ratio}x subscribers · {date}
- **Hook:** "{first line of the transcript}"
- **Why it worked:** {one sentence}

## 🧠 Patterns

- **{Pattern}:** {one sentence}, seen in {n} winners ({linked titles})

## 💡 Video Ideas

| # | Title | Opening line |
|---|---|---|
```

- Length: about 1,200 words. Up to 10 winners, best first, 3 to 5 patterns.
- Language: plain words and short, complete sentences.
- Bullets: one fact each, under 25 words, except quotes and verbatim titles.
- Links: build every link from IDs in the data. Never guess one.
- Thumbnails: the 320px `mqdefault.jpg` image, on its own line under the heading, linked to the video.

## Common Pitfalls

- Do not call a big channel's normal video a winner. Rank by views per subscriber, and show raw views beside it.
- Do not call something a pattern on one or two winners, or on winners from one channel.
- Do not mix Shorts and long videos. Shorts reach far beyond subscribers as a matter of course.
- Do not invent a hook when there is no transcript. Say none was available.
- Do not search more than four times. Reads are almost free; searches are what run out.
