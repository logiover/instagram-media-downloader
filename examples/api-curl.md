# Instagram Media Downloader — API & cURL examples

Call the [Instagram Media Downloader](https://apify.com/logiover/instagram-media-downloader) over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with your token from <https://console.apify.com/account/integrations>.

## Run and get download links in one request (synchronous)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~instagram-media-downloader/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "startUrls": [
      { "url": "https://www.instagram.com/reel/DUBZoWrAIDb/" },
      { "url": "https://www.instagram.com/p/DURLYJ_Ensp/" }
    ]
  }'
```

### Get CSV instead of JSON

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~instagram-media-downloader/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "startUrls": [ { "url": "https://www.instagram.com/reel/DUBZoWrAIDb/" } ] }' \
  -o instagram-media.csv
```

## Start a run asynchronously (large batch)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~instagram-media-downloader/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "startUrls": [
      { "url": "https://www.instagram.com/reel/DUBZoWrAIDb/" },
      { "url": "https://www.instagram.com/p/DURLYJ_Ensp/" },
      { "url": "https://www.instagram.com/reel/DABc123XyZ0/" }
    ]
  }'
```

The response contains a run `id` and `defaultDatasetId`.

### Poll the run status

```bash
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"
```

### Download the dataset once the run has finished

```bash
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json" -o instagram-media.json
```

Supported `format` values: `json`, `jsonl`, `csv`, `xlsx`, `xml`, `html`.
