# Instagram Media Downloader — Apify CLI examples

Run the [Instagram Media Downloader](https://apify.com/logiover/instagram-media-downloader) from your terminal with the Apify CLI. These commands call the hosted Actor — no source code is needed.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your Apify API token from https://console.apify.com/account/integrations
```

## Download a single Reel

```bash
apify call logiover/instagram-media-downloader --input '{
  "startUrls": [
    { "url": "https://www.instagram.com/reel/DUBZoWrAIDb/" }
  ]
}'
```

## Bulk mix of Reels & Posts

```bash
apify call logiover/instagram-media-downloader --input '{
  "startUrls": [
    { "url": "https://www.instagram.com/reel/DUBZoWrAIDb/" },
    { "url": "https://www.instagram.com/p/DURLYJ_Ensp/" },
    { "url": "https://www.instagram.com/reel/DABc123XyZ0/" }
  ]
}'
```

## Save output to a file

```bash
apify call logiover/instagram-media-downloader --input '{"startUrls":[{"url":"https://www.instagram.com/reel/DUBZoWrAIDb/"}]}' > instagram-media.json
```

Tip: run `apify call --help` to see all flags.
