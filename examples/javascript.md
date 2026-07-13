# Instagram Media Downloader — JavaScript (apify-client) examples

Call the [Instagram Media Downloader](https://apify.com/logiover/instagram-media-downloader) from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client). These snippets call the hosted Actor — no source code is involved.

## Install

```bash
npm install apify-client
```

## Run and read download links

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
for (const media of items) {
  console.log(`${media.type} by @${media.ownerUsername} → ${media.downloadUrl}`);
}
```

## Build the input from a list of URLs

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const urls = [
  'https://www.instagram.com/reel/DUBZoWrAIDb/',
  'https://www.instagram.com/p/DURLYJ_Ensp/',
  'https://www.instagram.com/reel/DABc123XyZ0/',
];

const run = await client.actor('logiover/instagram-media-downloader').call({
  startUrls: urls.map((url) => ({ url })),
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Extracted ${items.length} media files`);
```

## Download each file to disk (Node 18+)

```javascript
import { ApifyClient } from 'apify-client';
import { writeFile } from 'node:fs/promises';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/instagram-media-downloader').call({
  startUrls: [{ url: 'https://www.instagram.com/reel/DUBZoWrAIDb/' }],
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

for (const media of items) {
  const res = await fetch(media.downloadUrl);
  const buf = Buffer.from(await res.arrayBuffer());
  await writeFile(media.filename || 'instagram-media', buf);
  console.log('Saved', media.filename);
}
```

## CommonJS variant

```javascript
const { ApifyClient } = require('apify-client');
const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
// ...same as above
```
