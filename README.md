[Chewy Scraper](https://apify.com/fortuitous_pirate/chewy-scraper?fpr=data)

# Chewy Pet Products Scraper

## Overview

Extract pet product data from Chewy. com including prices, ratings, reviews, and availability. Search by category, brand, or keywords.

## Features

- Search by keywords to find specific results
- Filter results by category or type
- Export data in JSON, CSV, or Excel formats
- Includes ratings and review data
- Captures pricing information
- Captures images and media URLs

## Use Cases

- **Monitor** - Monitor competitor pricing and product availability
- **Track** - Track MAP (Minimum Advertised Price) compliance
- **Build** - Build product catalogs for comparison shopping
- **Analyze** - Analyze product assortment and inventory trends

## Input Parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `category` | string **(required)** | Category to scrape (e.g., 'dog-food', 'cat-food', 'dog-treats') | `dog-food` |
| `maxProducts` | integer | Maximum number of products to scrape | `50` |
| `scrapeDetails` | boolean | Whether to visit each product page for full details (slower but more data) | false |
| `minDelaySeconds` | integer | Minimum delay between requests to avoid rate limiting | `3` |
| `maxDelaySeconds` | integer | Maximum delay between requests | `8` |
| `proxyConfiguration` | object | Proxy settings - RESIDENTIAL proxies strongly recommended for Chewy | `{...}` |

## Output Example

Each result contains structured data like this:

```
{
  "productId": "ABC-12345",
  "name": "Chewy Pet Products Sample Item",
  "brand": "Brand Name",
  "price": 29.99,
  "priceFormatted": 29.99,
  "originalPrice": 29.99,
  "onSale": "Sample onSale",
  "rating": 4.5,
  "reviewCount": 127,
  "category": "Standard",
  "imageUrl": "https://example.com/images/sample.jpg",
  "url": "https://example.com/item/12345"
}
```

## Pricing

This actor uses pay-per-result pricing:

- **$0.003** per result
- **$3.00** per 1,000 results

No monthly fees. You only pay for what you scrape. [Apify Free plan](https://apify.com/pricing) includes $5/month in platform credits.

## How to Run

### Apify Console

1. Go to the [Chewy Pet Products Scraper](https://apify.com/fortuitous_pirate/chewy-scraper) actor page
2. Configure your input parameters
3. Click **Start** and wait for the results
4. Download data in JSON, CSV, or Excel format

### API

```
curl -X POST "https://api.apify.com/v2/acts/fortuitous_pirate~chewy-scraper/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 10}'
```

### Python SDK

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("fortuitous_pirate/chewy-scraper").call(
    run_input={"maxItems": 10}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Integration

Connect Chewy Pet Products Scraper with your existing tools and workflows:

- **API access** - Programmatic access via [Apify API](https://docs.apify.com/api/v2)
- **Webhooks** - Get notified when scraping completes
- **Scheduling** - Set up recurring runs on any schedule
- **Zapier / Make** - Connect with 5,000+ apps via [Apify integrations](https://apify.com/integrations)
- **Python / Node.js SDKs** - Native client libraries for easy integration