# YouTube Influencer Discovery Scraper — JavaScript (apify-client)

Install the client, then call the hosted Actor. This is client code — not Actor source.

```bash
npm install apify-client
```

## Micro-influencers in a niche, contactable only
```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/youtube-influencer-discovery-scraper').call({
  searchQueries: ['home workout', 'healthy recipes'],
  minSubscribers: 5000,
  maxSubscribers: 100000,
  requireEmail: true,
  maxChannelsPerQuery: 50,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Got ${items.length} creators`);
```

## Rank discovered creators by engagement rate
```js
const run = await client.actor('logiover/youtube-influencer-discovery-scraper').call({
  searchQueries: ['personal finance', 'tech reviews'],
  maxChannelsPerQuery: 40,
  recentVideosForStats: 15,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
const ranked = items
  .map(c => ({ channel: c.channelTitle, email: c.email, er: parseFloat(c.engagementRatePct) }))
  .sort((a, b) => b.er - a.er)
  .slice(0, 15);
console.table(ranked);
```

## Enrich a list of channels you already have
```js
const run = await client.actor('logiover/youtube-influencer-discovery-scraper').call({
  channels: ['@nischa', 'https://www.youtube.com/@mkbhd', 'UCBJycsmduvYEL83R_U4JriQ'],
  recentVideosForStats: 12,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

## CommonJS
```js
const { ApifyClient } = require('apify-client');
const client = new ApifyClient({ token: 'YOUR_TOKEN' });
// ...same calls as above
```

▶️ Actor page: https://apify.com/logiover/youtube-influencer-discovery-scraper
