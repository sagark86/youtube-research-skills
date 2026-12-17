---
name: niche-validator-free
description: Use when the user wants to know whether a YouTube or Shorts niche, or a shortlist of up to three, is worth entering, without TubeLab. Requires the free YouTube Data API MCP.
license: MIT
metadata:
  version: "1.0"
  requires: youtube-data-api
---

# Niche Validator (free)

## Overview

One niche, one verdict: enter, enter with a twist, or stay out. A shortlist of up to three is compared first. The real test is whether small and new channels are breaking in, not how big the leaders are.

**Without TubeLab:** no niche growth over time, no revenue or RPM data, and no ad status. The verdict rests on a sample of about 50 channels and a rough public RPM band.

## Workflow

1. Clarify scope only if needed. Name the niche in 2 to 3 words. Defaults: the last 3 months, English, the format the user makes.
2. For each niche, run two searches, 50 results each, sorted by views over the window, from two phrasings. For Shorts, set the duration to short and add "shorts". That is 200 units a niche.
3. Read every video and channel, in batches. Keep the right format and channels whose titles serve the niche. Skip channels under 1,000 subscribers.
4. Answer four questions from that sample:
   - **Demand:** the median views of the sampled videos.
   - **Small channels win:** the share of channels under 50,000 subscribers with a video above 2 views per subscriber.
   - **Newcomers win:** how many channels created in the last two years have such a video.
   - **Concentration:** the share of total views taken by the top three channels.
5. Judge money from the topic alone: name the usual RPM band for the niche, labelled a rough public estimate, and one income route beyond ads.
6. Give the verdict. Enter when small or new channels win often and the top three do not take most views. Enter with a twist when demand is high but leaders dominate. Stay out when demand is low or newcomers never win.
7. Name the winning formats with proof, what the leaders never cover, and two or three twists. Fetch and view the thumbnail of every video you feature.

## Output Format

```markdown
# ⚖️ Niche Verdict (free API): {niche}

- **Verdict:** {enter, enter with a twist, or stay out}, {why, with numbers}
- **Sample:** {n} videos from {n} channels, {window}, {format}
- **Quota used:** about {n} of 10,000 daily units

## 🆚 Shortlist
{Only with a shortlist.}

| Niche | Median views | Small channels win | Newcomers win | Top 3 share | Verdict |
|---|---:|---:|---:|---:|---|

## 📈 The Niche in Numbers

| Question | Answer | Channels |
|---|---|---:|
| How much demand? | {median views} | {n} |
| Do small channels win? | {share} | {n} |
| Do newcomers win? | {n} channels created in the last two years | {n} |
| Do leaders dominate? | top 3 take {share} of views | {n} |
| Money (rough estimate) | {RPM band}, plus {income route} | not from data |

## 🏆 Winning Formats

### {Format}

[![]({thumbnail})]({video url})

- **Proof:** [{title}]({video url}) · [{channel}]({channel url}) · {subscribers} · {views} · {ratio}x · {date}

## 🔀 Twists
- **{Twist}:** {one sentence}, first title "{title}"
```

- Length: about 900 words for one niche.
- Language: plain words and short, complete sentences.
- Bullets: one fact each, under 25 words, except verbatim titles.
- Links: build every link from IDs in the data. Never guess one.
- Thumbnails: the 320px `mqdefault.jpg` image, on its own line under the heading, linked to the video.

## Common Pitfalls

- Do not call a niche saturated because the leaders are big. Saturated means newcomers stop winning.
- Do not count off-topic channels that a keyword pulled in. Check the titles.
- Do not present the RPM band as data. The free API has no revenue figures.
- Do not trust huge views with almost no likes, which are often paid.
- Do not compare Shorts and long-form niches on the same numbers.
