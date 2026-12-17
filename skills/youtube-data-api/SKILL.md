---
name: youtube-data-api
description: Use when running research on the free YouTube Data API MCP instead of TubeLab, when a YouTube MCP call fails or runs out of quota, or when the user asks how the free setup, quota or outlier math works.
license: MIT
metadata:
  version: "1.0"
  kind: data-layer
---

# YouTube Data API MCP: the free data layer

This is the free counterpart of `tubelab-mcp`. It runs on the community server [`@kirbah/mcp-youtube`](https://github.com/kirbah/mcp-youtube), which wraps the official YouTube Data API v3 with a free Google API key. It returns plain public numbers: views, likes, comments, subscribers, publish dates and durations. Everything TubeLab precomputes, such as outlier ratios, channel averages and Shorts flags, you work out yourself from those numbers, as described below.

The workflow skills that end in `-free` (`niche-finder-free`, `outlier-finder-free`, `niche-validator-free`) run on this server alone. The other skills in this repo still assume TubeLab; see "Running a TubeLab skill on the free server" at the end.

## Connect and check

1. Get a free API key. In the Google Cloud Console (https://console.cloud.google.com), create a project, open **APIs & Services > Library**, enable **YouTube Data API v3**, then **Credentials > Create credentials > API key**. Restrict the key to the YouTube Data API v3. No billing account is needed.
2. Install Node.js 22 or newer (https://nodejs.org). The server is a small Node process, so it runs fine on a low-end laptop with no GPU.
3. Register the server in your MCP client:

```json
{
  "mcpServers": {
    "youtube": {
      "command": "npx",
      "args": ["-y", "@kirbah/mcp-youtube"],
      "env": { "YOUTUBE_API_KEY": "your key here" }
    }
  }
}
```

- Claude Desktop: put that block in `claude_desktop_config.json` (Settings > Developer > Edit Config) and restart the app.
- Claude Code: `claude mcp add youtube -e YOUTUBE_API_KEY=your-key -- npx -y @kirbah/mcp-youtube`. The plugin's `.mcp.json` also registers it and reads `YOUTUBE_API_KEY` from your environment.
- On Windows, if `npx` fails, use `"command": "cmd"` and `"args": ["/c", "npx", "-y", "@kirbah/mcp-youtube"]`.
- A MongoDB connection string (`MDB_MCP_CONNECTION_STRING`) is optional. It adds a cache and unlocks `findConsistentOutlierChannels`. The free skills do not need it.

To check the connection, call `getVideoCategories` with `regionCode: "US"`. It costs 1 unit.

## Quota

The key gives 10,000 units a day. The count resets at midnight Pacific Time. When it runs out, every call fails until the reset, so plan the run before you start.

| Tool | Cost in units | Use it for |
|---|---|---|
| `searchVideos` | 100 for every 50 results | Videos or channels (`type: "channel"`) by keyword, with `order` (`relevance`, `date`, `viewCount`), `recency` (`pastWeek` to `pastYear`), `videoDuration` and `regionCode`. Returns IDs, titles and dates only, no numbers. |
| `getVideoDetails` | 1 per video | Views, likes, comments, duration, publish date, category. Pass many IDs in one call. |
| `getChannelStatistics` | 1 per channel | Subscribers, total views, video count, creation date. Needs `UC...` IDs. |
| `getChannelTopVideos` | 101 or more | A channel's most viewed videos of all time. Expensive; use only for a channel you study closely. |
| `getTrendingVideos` | 1 | The most popular chart for a region and category. Mostly big channels. |
| `getVideoComments` | 1, plus 1 per comment whose replies you ask for | Top or newest comments. Keep `maxReplies` at 0. |
| `getTranscripts` | 0 | Captions, as key segments or full text. Works without a key. |
| `getVideoCategories` | 1 | Category IDs for a region. |
| `findConsistentOutlierChannels` | several thousand | Only listed when MongoDB is set. The free skills do not use it. |

Rules that keep a run inside the quota:

- Searches are the cost. Keep `maxResults` at 50, which is one page and 100 units. Never ask for 500, which is 1,000 units.
- Reads are cheap. Read every video and channel that a search returned, in batches.
- A typical free skill run uses 500 to 1,500 units, so five to fifteen runs fit in a day. Say how many units the run used at the end of the report.

## Outlier math

TubeLab gives a ratio for each video. Here you build it from two cheap reads.

- **Views per subscriber** = video views / channel subscribers. Above 1 means the video reached beyond the channel's own audience. Above 3 is a strong outlier.
- **Ratio to channel average** = video views / (channel total views / channel video count). This is a lifetime average, so it is rough: old hits raise it, and Shorts mixed with long videos skew it. Label it "against lifetime average".
- **Views per day** = views / days since publish. Use it to compare videos of different ages.
- Rank by views per subscriber first, and show raw views next to it. Ignore channels under 1,000 subscribers for ratios, because tiny bases make huge ratios that mean nothing.
- Hidden subscriber counts come back as 0 or empty. Say "subscribers hidden" and use the ratio to lifetime average instead.

## Shorts

The API has no Shorts flag. A Short is a vertical video of 3 minutes or less.

- To find Shorts, search with `videoDuration: "short"` (under 4 minutes) and add "shorts" to the query. Then keep only videos whose `duration` from `getVideoDetails` is 180 seconds or less (`PT3M` or shorter).
- To leave Shorts out, search with `videoDuration: "medium"` or `"long"`.
- Never mix Shorts and long videos in one ranking. Shorts get far more views per subscriber.
- Link a Short as `https://www.youtube.com/shorts/<id>`.

## Identifiers and links

- Video link: `https://www.youtube.com/watch?v=<id>`. Channel link: `https://www.youtube.com/channel/<channelId>`. Build them only from IDs in tool data.
- Thumbnail: `https://i.ytimg.com/vi/<id>/mqdefault.jpg`, built from the video ID. Fetch it and look at it.
- To find a channel ID from a name or handle, search with `type: "channel"` (100 units) once, then reuse the ID.

## What the free server cannot do

Say so in the report when a job needs one of these. Never fill the gap with a guess.

- No search by channel size, age or views per subscriber. You find candidates by keyword and filter them after reading.
- No audience estimates, revenue, RPM, ad status or income methods. Estimate money only from the niche's usual RPM band, labelled as a rough public estimate.
- No niche growth over time, no Content Authenticity or AI-made flag, no similar-channel search and no trending title formulas. Judge quality and AI use by looking at thumbnails, titles and a transcript.
- No list of a channel's recent uploads at low cost. Use a channel search with `channelId` and `order: "date"` (100 units) only when a skill truly needs it.

## Running a TubeLab skill on the free server

Reads map one to one: TubeLab's video, channel, comment and transcript reads become `getVideoDetails`, `getChannelStatistics`, `getVideoComments` and `getTranscripts`. So `comment-mining` and `script-breakdown` work almost unchanged. Replace each outlier or channel search with one `searchVideos` call sorted by views in the same window, then apply the outlier math above. Skip any step that needs a field from the list above, and write "not available on the free API" where its number would go.
