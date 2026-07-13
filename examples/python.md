# Instagram Media Downloader — Python (apify-client) examples

Call the [Instagram Media Downloader](https://apify.com/logiover/instagram-media-downloader) from Python with the official [`apify-client`](https://pypi.org/project/apify-client/). These snippets call the hosted Actor — no source code is involved.

## Install

```bash
pip install apify-client
```

## Run and read download links

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/instagram-media-downloader").call(run_input={
    "startUrls": [
        {"url": "https://www.instagram.com/reel/DUBZoWrAIDb/"},
        {"url": "https://www.instagram.com/p/DURLYJ_Ensp/"},
    ],
})

for media in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(f"{media['type']} by @{media.get('ownerUsername')} -> {media['downloadUrl']}")
```

## Build the input from a list of URLs

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

urls = [
    "https://www.instagram.com/reel/DUBZoWrAIDb/",
    "https://www.instagram.com/p/DURLYJ_Ensp/",
    "https://www.instagram.com/reel/DABc123XyZ0/",
]

run = client.actor("logiover/instagram-media-downloader").call(run_input={
    "startUrls": [{"url": u} for u in urls],
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
print(f"Extracted {len(items)} media files")
```

## Download each file to disk

```python
import requests
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/instagram-media-downloader").call(run_input={
    "startUrls": [{"url": "https://www.instagram.com/reel/DUBZoWrAIDb/"}],
})

for media in client.dataset(run["defaultDatasetId"]).iterate_items():
    resp = requests.get(media["downloadUrl"])
    name = media.get("filename") or "instagram-media"
    with open(name, "wb") as f:
        f.write(resp.content)
    print("Saved", name)
```

## Export the results to CSV

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/instagram-media-downloader").call(run_input={
    "startUrls": [
        {"url": "https://www.instagram.com/reel/DUBZoWrAIDb/"},
        {"url": "https://www.instagram.com/p/DURLYJ_Ensp/"},
    ],
})

csv_bytes = client.dataset(run["defaultDatasetId"]).download_items(item_format="csv")
with open("instagram_media.csv", "wb") as f:
    f.write(csv_bytes)

print("Saved instagram_media.csv")
```
