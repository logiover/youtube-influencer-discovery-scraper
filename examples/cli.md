# YouTube Influencer Discovery Scraper — Apify CLI examples

Client-side usage of the hosted Actor. Nothing here is Actor source code.

## Install & log in
```bash
npm i -g apify-cli
apify login   # paste your Apify API token
```

## Micro-influencers in a niche, contactable only
```bash
apify call logiover/youtube-influencer-discovery-scraper --input '{
  "searchQueries": ["home workout", "healthy recipes"],
  "minSubscribers": 5000,
  "maxSubscribers": 100000,
  "requireEmail": true,
  "maxChannelsPerQuery": 50
}'
```

## Broad niche discovery, ranked by engagement
```bash
apify call logiover/youtube-influencer-discovery-scraper --input '{
  "searchQueries": ["personal finance", "tech reviews", "home barista"],
  "sortBy": "engagement_desc",
  "maxChannelsPerQuery": 40,
  "recentVideosForStats": 15,
  "maxResults": 200
}'
```

## Enrich a list of channels you already have
```bash
apify call logiover/youtube-influencer-discovery-scraper --input '{
  "channels": ["@nischa", "https://www.youtube.com/@mkbhd", "UCBJycsmduvYEL83R_U4JriQ"],
  "recentVideosForStats": 12
}'
```

## Regional discovery (e.g. UK)
```bash
apify call logiover/youtube-influencer-discovery-scraper --input '{
  "searchQueries": ["personal finance"],
  "region": "GB",
  "requireEmail": true,
  "maxChannelsPerQuery": 40
}'
```

## Export the last run's dataset as CSV
```bash
apify dataset:get-items <datasetId> --format csv > influencers.csv
```

▶️ Actor page: https://apify.com/logiover/youtube-influencer-discovery-scraper
