# TikTok Video Scraper - Views, Likes & Transcript

> **This repository holds usage examples only.** The scraper itself runs on Apify:
> **[https://apify.com/sumitr_mardy/tiktok-video-scraper](https://apify.com/sumitr_mardy/tiktok-video-scraper)** (no install, no server, pay per result).
>
> Examples here: [Python](examples/run.py) · [Node.js](examples/run.mjs) · [cURL](examples/run.sh) · [input.json](examples/input.json)

Paste TikTok video links and get one row per video: views, likes, comments, shares, saves, caption, hashtags, mentions, sound, duration, posting time, author stats and, if you want it, **the spoken transcript** from TikTok's own captions. Built for campaign reporting, creator vetting, content research and feeding videos to AI tools as text.

**$0.50 per 1,000 videos, transcript included at no extra cost.** Missing videos and invalid lines are returned free. No TikTok login, no cookies.

## What you get

| Field | Example |
|---|---|
| `views`, `likes`, `comments`, `shares`, `saves`, `reposts` | 6800000, 419300, 5970, 16600, 22163, 0 |
| `caption`, `hashtags`, `mentions` | "Made it, just in time! #comedy", ["learnfromkhaby","comedy"], [] |
| `createTime`, `durationSeconds` | 2025-02-21T17:53:48Z, 20 |
| `transcript`, `transcriptLanguage` | "every country on this map is a country that...", eng-US |
| `subtitles` | every caption track: language, source (ASR = speech recognition, LC = creator, MT = machine translation), url |
| `authorUsername`, `authorFollowers`, `authorLikes`, `authorVideos`, `authorVerified` | khaby.lame, 162900000, ... |
| `musicTitle`, `musicAuthor`, `musicOriginal`, `musicId` | ominous, insensible, false |
| `width`, `height`, `coverUrl` | 576, 1024, cover image (TikTok links expire) |
| `location`, `language`, `isAd`, `isAiGenerated` | US, en, false, false |
| `status` | `ok`, `not_found`, `unavailable`, `failed`, `invalid_input`, `cost_limit_reached` |
| `input`, `id`, `url`, `scrapedAt` | the line you gave, video id, canonical link, lookup time |

One row per input line, fixed shape: numbers always numbers, lists always lists, text always text. `status` says why a row is empty.

## How to use it

Put one video per line. All of these work:

```
https://www.tiktok.com/@khaby.lame/video/7473932112865840406
https://vm.tiktok.com/ZMabc123/
7460972535832644907
```

Turn on **Include transcript** to get the spoken text. TikTok has captions for many talking videos but not for music-only clips; those return an empty `transcript`. The original-language track is preferred over machine translations.

Duplicates are looked up and billed once.

## Pricing

Pay per event, **$0.0005 per video found** ($0.50 per 1,000), cheaper on higher Apify plans. The transcript costs nothing extra. `not_found`, `unavailable`, `failed` and `invalid_input` rows are free. Apify adds its standard tiny start event per run.

## Status, measured

| | |
|---|---|
| Reference run, 20 lines | 18 videos found, 1 deleted video `not_found`, 1 invalid line, 4 s |
| Transcripts | 6 of 18 videos had caption tracks; all 6 returned text |
| Access | plain requests from Apify's servers, no proxy, no blocks in testing |

## Honest limits

- **You bring the links.** This Actor reads videos you list; it does not search hashtags, sounds or profiles for videos (TikTok does not expose those lists to signed-out visitors).
- **No comments text and no video download.** Counts are included; comment threads and video files need a logged-in session.
- `transcript` exists only when TikTok itself has captions for the video.
- Public data only. Use it in line with TikTok's terms and the privacy laws that apply to you.


<!-- seo:start -->
## What can you do with TikTok videos data?

- Track views, likes and shares of campaign videos
- Get TikTok transcripts for content research
- Compare performance of creator videos

## How to scrape TikTok videos

1. Open the actor and click **Try for free** (an Apify account is free, no card needed).
2. Fill in **TikTok video URLs or ids**.
3. Click **Start** and wait for the run to finish.
4. Download the results as JSON, CSV, Excel or HTML, or get them through the API, Zapier, Make, n8n or MCP.

## How much does it cost to scrape TikTok videos?

It costs **$0.50 per 1,000 videos** on the free plan, less on paid Apify plans, and failed inputs cost nothing. Apify's free plan includes $5 of monthly credit, which covers about **10,000 videos** every month.

## Is it legal to scrape TikTok videos?

This actor only reads publicly available data and does not log in. Scraping public data is generally lawful, but results can include personal data protected by GDPR, CCPA and similar laws, and each website has its own terms. Use the data for legitimate purposes and ask a lawyer if you are unsure.

## Related scrapers

- [TikTok Profile Scraper](https://apify.com/sumitr_mardy/tiktok-profile-stats)
- [Instagram Reels Transcript](https://apify.com/sumitr_mardy/instagram-reels-transcript)

<!-- seo:end -->

## Use it from AI agents (MCP)

Hosted, with OAuth sign-in (Claude, Cursor, VS Code and others):

```json
{
    "mcpServers": {
        "tiktok-videos": {
            "url": "https://mcp.apify.com/?tools=sumitr_mardy/tiktok-video-scraper"
        }
    }
}
```

With an API token instead of OAuth:

```json
{
    "mcpServers": {
        "tiktok-videos": {
            "url": "https://mcp.apify.com/?tools=sumitr_mardy/tiktok-video-scraper",
            "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
        }
    }
}
```

Local stdio:

```json
{
    "mcpServers": {
        "tiktok-videos": {
            "command": "npx",
            "args": ["-y", "@apify/actors-mcp-server", "--actors", "sumitr_mardy/tiktok-video-scraper"],
            "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN" }
        }
    }
}
```

Tip for agents: set `includeSubtitles: true` to read what a video says without downloading it.

## Run it from code

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("sumitr_mardy/tiktok-video-scraper").call(run_input={
    "videoUrls": ["https://www.tiktok.com/@khaby.lame/video/7473932112865840406"],
    "includeSubtitles": True,
})
for v in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(v["authorUsername"], v["views"], v["likes"], v["transcript"][:80])
```

cURL (waits for the run and returns the rows):

```bash
curl -X POST "https://api.apify.com/v2/acts/sumitr_mardy~tiktok-video-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"videoUrls":["7473932112865840406"],"includeSubtitles":true}'
```

## Node.js

```js
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor("sumitr_mardy/tiktok-video-scraper").call({
  "videoUrls": [
    "https://www.tiktok.com/@khaby.lame/video/7473932112865840406",
    "https://www.tiktok.com/@duolingo/video/7478894462014442798",
    "7460972535832644907"
  ]
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

## FAQ

**Is the transcript AI-generated by you?** No. It is the caption track TikTok already has for the video (speech recognition or the creator's own captions), returned as plain text.

**Can I track a campaign over time?** Schedule the same list daily; every row carries `scrapedAt`.

**Why is a row `not_found`?** The video was deleted, made private or the id is wrong. Those rows are free.
