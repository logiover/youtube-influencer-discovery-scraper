# YouTube Influencer Discovery Scraper — Python (apify-client)

Install the client, then call the hosted Actor. This is client code — not Actor source.

```bash
pip install apify-client
```

## Micro-influencers in a niche, contactable only
```python
from apify_client import ApifyClient

client = ApifyClient(token="YOUR_TOKEN")

run = client.actor("logiover/youtube-influencer-discovery-scraper").call(run_input={
    "searchQueries": ["home workout", "healthy recipes"],
    "minSubscribers": 5000,
    "maxSubscribers": 100000,
    "requireEmail": True,
    "maxChannelsPerQuery": 50,
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"Got {len(items)} creators")
```

## Rank by engagement rate into a pandas DataFrame
```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient(token="YOUR_TOKEN")
run = client.actor("logiover/youtube-influencer-discovery-scraper").call(run_input={
    "searchQueries": ["personal finance", "tech reviews"],
    "maxChannelsPerQuery": 40,
    "recentVideosForStats": 15,
})

df = pd.DataFrame(client.dataset(run["defaultDatasetId"]).list_items().items)
df["engagementRatePct"] = pd.to_numeric(df["engagementRatePct"], errors="coerce")
top = df.sort_values("engagementRatePct", ascending=False)
print(top[["channelTitle", "email", "subscriberCount", "engagementRatePct"]].head(15))
```

## Enrich a list of channels you already have
```python
run = client.actor("logiover/youtube-influencer-discovery-scraper").call(run_input={
    "channels": ["@nischa", "https://www.youtube.com/@mkbhd", "UCBJycsmduvYEL83R_U4JriQ"],
    "recentVideosForStats": 12,
})
print(list(client.dataset(run["defaultDatasetId"]).iterate_items()))
```

▶️ Actor page: https://apify.com/logiover/youtube-influencer-discovery-scraper
