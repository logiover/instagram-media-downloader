# Instagram Media Downloader — HD Reels, Posts & Stories (Direct Links, No Login) 📸

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/instagram-media-downloader) ![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f) ![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6) ![Social Media](https://img.shields.io/badge/Category-Social%20Media-8B5CF6) ![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)

### ▶️ [Run Instagram Media Downloader on Apify](https://apify.com/logiover/instagram-media-downloader)

A fast, professional **Instagram media downloader** that extracts **direct HD download links** for **Reels, Posts and Stories**. Paste one link or hundreds, and get back a clean dataset of **download URLs, media type, owner, caption, likes, views and thumbnails**, ready to export to JSON, CSV or Excel. **No Instagram login, no cookies, no Graph API token required.**

This is a lightweight **Instagram API alternative** for saving Reels, Posts and Stories in bulk — no app review, no access tokens, no account risk. Drop in a batch of URLs, run it, and pull a direct `downloadUrl` for every media file. Perfect for content archiving, social media management and automation pipelines in n8n, Zapier and Make.

> **This repository is documentation only.** The Actor itself runs on the Apify platform — there is no source code here. ▶️ **[Run it on Apify »](https://apify.com/logiover/instagram-media-downloader)**

---

## ✨ What you get

Every run returns one row per downloadable media item with **10 clean fields**, exportable to JSON, CSV, Excel, JSONL or XML.

- 🎬 **Reels, Posts & Stories** — handles individual Instagram Reel, Post and Story links in one Actor.
- 📦 **Bulk processing** — paste hundreds of URLs at once for high-volume extraction in a single run.
- 🖼️ **Accurate media type** — each result is correctly tagged `video` or `image`, detected from the real media file.
- 🔗 **HD direct links** — returns the high-quality direct file URL plus a preview thumbnail.
- 📝 **Rich metadata** — captures owner username, caption, like count and view count alongside the media.
- 🔑 **No login, no cookies** — extracts from public Reel, Post and Story links with no Instagram account, so no account is used or risked.
- 🤝 **Automation friendly** — built for n8n, Zapier and Make.com pipelines.

## 💡 Use cases

- **Content archiving** — save your own Reels, Posts and Stories in HD before they expire or are removed.
- **Social media management** — pull media and captions for repurposing across other channels.
- **Creator & agency workflows** — batch-download campaign assets and reference clips for editing.
- **Research & monitoring** — collect public media plus like/view metrics for trend and engagement analysis.
- **Automation pipelines** — feed direct download links into n8n, Zapier or Make.com to move media between tools automatically.
- **Backup & compliance** — keep an organized archive of published content with source URLs and timestamps.

## 🚀 Quick start

Run this Actor from the Apify Console, the CLI, the API, or the official JavaScript / Python clients.

### 1. Apify Console (no code)

1. Open the **[Instagram Media Downloader](https://apify.com/logiover/instagram-media-downloader)** on Apify.
2. Click **Try for free**. Paste your Instagram Reel / Post / Story links into **Instagram Links** — or leave it empty to download a couple of popular public posts as a sample.
3. Click **Start**, then open the **Output** tab and download the links and metadata as CSV, JSON or Excel.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/instagram-media-downloader --input '{
  "startUrls": [
    { "url": "https://www.instagram.com/reel/DUBZoWrAIDb/" },
    { "url": "https://www.instagram.com/p/DURLYJ_Ensp/" }
  ]
}'
```

### 3. API / cURL

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~instagram-media-downloader/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "startUrls": [
      { "url": "https://www.instagram.com/reel/DUBZoWrAIDb/" }
    ]
  }'
```

### 4. JavaScript (apify-client)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/instagram-media-downloader').call({
  startUrls: [
    { url: 'https://www.instagram.com/reel/DUBZoWrAIDb/' },
    { url: 'https://www.instagram.com/p/DURLYJ_Ensp/' },
  ],
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### 5. Python (apify-client)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/instagram-media-downloader").call(run_input={
    "startUrls": [
        {"url": "https://www.instagram.com/reel/DUBZoWrAIDb/"},
        {"url": "https://www.instagram.com/p/DURLYJ_Ensp/"},
    ],
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["downloadUrl"])
```

More detailed, copy-pasteable recipes live in [`examples/`](./examples).

## 📥 Input

The Actor takes a single input — `startUrls`, a list of Instagram Reel / Post / Story links.

| Field | Type | Description |
|-------|------|-------------|
| `startUrls` | array | Instagram Reel, Post or Story URLs to download. Each item is an object with a `url` key. Profile links are not supported and are skipped. Leave empty to download a couple of popular public posts as a sample. |

> **Note:** Use links to *individual* posts, reels or stories (e.g. `instagram.com/reel/…` or `instagram.com/p/…`). Profile links (`instagram.com/username/`) are not supported.

### Example — bulk mix of Reels & Posts

```json
{
  "startUrls": [
    { "url": "https://www.instagram.com/reel/DUBZoWrAIDb/" },
    { "url": "https://www.instagram.com/p/DURLYJ_Ensp/" },
    { "url": "https://www.instagram.com/reel/DABc123XyZ0/" }
  ]
}
```

## 📤 Output

Clean, machine-ready JSON — one row per downloadable media item. Here is a sample record:

```json
{
  "sourceUrl": "https://www.instagram.com/reel/DUBZoWrAIDb/",
  "type": "video",
  "ownerUsername": "natgeo",
  "caption": "Behind the scenes on our latest shoot 🎥",
  "likes": 48213,
  "views": 1204567,
  "productType": "clips",
  "filename": "instagram_DUBZoWrAIDb.mp4",
  "downloadUrl": "https://…/video.mp4",
  "thumbnail": "https://…/thumb.jpg",
  "scrapedAt": "2026-07-06T12:00:00.000Z"
}
```

| Field | Description |
|-------|-------------|
| `sourceUrl` | The original Instagram link you provided |
| `type` | `video` or `image` — detected from the real media file |
| `ownerUsername` | Username of the account that posted the media |
| `caption` | Post / reel caption text, if available |
| `likes` | Like count, if exposed publicly |
| `views` | View count (for videos / reels), if available |
| `productType` | Instagram product type (e.g. clips, feed) |
| `filename` | Suggested filename for the download |
| `downloadUrl` | High-quality direct link to the media file |
| `thumbnail` | Preview image of the content |
| `scrapedAt` | ISO 8601 timestamp of the extraction |

## 🔌 Integrations & automation

- **Schedules** — archive new media on a recurring basis with the Apify Scheduler.
- **Webhooks** — push download links to your storage or database when a run completes.
- **Google Sheets** — sync results into a spreadsheet — for example, auto-saving every Reel URL you drop into a sheet.
- **Amazon S3 / storage** — send media links straight to your own bucket.
- **Zapier, Make, n8n & Pipedream** — build automated media pipelines across thousands of apps.
- **Apify API** — pull datasets programmatically from any language.

## 📦 Export formats

Download every run's dataset as **CSV, JSON, JSONL, Excel (XLSX) or XML** from the Console, or fetch it via the Apify API with a `format` query parameter.

## ❓ FAQ

### How do I download Instagram Reels, Posts and Stories?

Open the **[Instagram Media Downloader](https://apify.com/logiover/instagram-media-downloader)** on Apify, paste your Reel / Post / Story links into `startUrls`, and click **Start**. Each media file comes back with a direct `downloadUrl` and metadata you can export to CSV or JSON.

### Is this an Instagram API alternative?

Yes. It returns download links for Reels, Posts and Stories as structured data without the official Graph API, app review or access tokens — a lightweight Instagram API alternative.

### Can I download Instagram media without an API key or login?

Yes. The Actor extracts media from public Reel, Post and Story links without an Instagram account, cookies or sign-in — so no account is used or risked. You only need an Apify account.

### Is there a bulk Instagram media downloader mode?

Yes. Paste hundreds of Reel, Post or Story URLs into `startUrls` at once and the Actor processes them in a single run, returning a direct `downloadUrl` for each media file.

### Which Instagram links are supported?

Individual Reel (`instagram.com/reel/…`), Post (`instagram.com/p/…`) and Story links. Profile links (`instagram.com/username/`) are not supported and are skipped.

### Does it download in HD?

Yes. The `downloadUrl` points to the high-quality direct media file, and each item is tagged `video` or `image` based on the real file type.

### How many media items can I get per run?

As many as URLs you provide — the Actor is built to process large batches of links in one run.

### Does the downloader capture likes and views?

Yes, when they are publicly available: each record can include `ownerUsername`, `caption`, `likes` and `views` alongside the download link.

### How do I export Instagram data to CSV or JSON?

Every run writes results to an Apify dataset. After it finishes you can export the download links and metadata as **CSV, JSON, JSONL, Excel or XML** straight from the Console, or pull them via the Apify API.

### Is it legal to download Instagram media?

The Actor accesses only publicly available media. You are responsible for respecting the content owner's rights, Instagram's terms and applicable copyright and privacy laws — downloaded media is for permitted, lawful use only. This is an independent tool and is not affiliated with or endorsed by Instagram or Meta.

## 🔗 Related actors by logiover

Building a broader social or creator dataset? Pair the Instagram downloader with:

- 🐦 [Twitter/X Media Downloader](https://apify.com/logiover/twitter-x-media-downloader)
- 📹 [Facebook Video Downloader](https://apify.com/logiover/facebook-video-downloader)
- 🎵 [TikTok Hashtag Video Scraper](https://apify.com/logiover/tiktok-hashtag-video-scraper)

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)**.

---

📄 **Documentation only** — the Actor runs on the Apify platform; no source code is included in this repository. ▶️ **Run it:** https://apify.com/logiover/instagram-media-downloader

Licensed under the [MIT License](./LICENSE) · © 2026 logiover
