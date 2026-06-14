[Dref Reviews Parser](https://apify.com/getdataforme/dref-reviews-parser?fpr=data)

## Introduction

The Dref Reviews Parser is a powerful tool designed to extract detailed product reviews from Dreft's online store. This actor is ideal for businesses and researchers looking to gather insights from customer feedback, enabling informed decision-making and strategic planning.

## Features

- **Efficient Data Extraction**: Quickly scrape reviews from Dreft product pages.
- **High-Quality Data**: Ensures accurate and comprehensive review data.
- **Customizable Crawling**: Configure start URLs and proxy settings for tailored data collection.
- **Scalable Performance**: Handle up to 100 requests per crawl efficiently.
- **Reliable Proxy Support**: Utilize Apify's residential proxies for anonymity.
- **Structured Output**: Receive data in a well-organized JSON format.
- **User-Friendly Interface**: Easy setup and monitoring through the Apify platform.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| startUrls | array | Yes | URLs to start the crawling process. | `["https://www.dreft.com/en-us/shop-products/detergent-pacs/dreft-laundry-detergent-pacs-light-scent-lavender"]` |
| proxyConfiguration | object | No | Specifies proxy servers for anonymity. | `{"useApifyProxy": true, "apifyProxyGroups": ["RESIDENTIAL"]}` |
| maxRequestsPerCrawl | integer | No | Maximum number of requests per crawl session. | `100` |

## Example Usage

### Input JSON

```
{
  "startUrls": [
    {
      "url": "https://www.dreft.com/en-us/shop-products/detergent-pacs/dreft-laundry-detergent-pacs-light-scent-lavender"
    }
  ],
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  },
  "maxRequestsPerCrawl": 100
}
```

### Output JSON

```
[
  {
    "productUrl": "https://www.dreft.com/en-us/shop-products/detergent-pacs/dreft-laundry-detergent-pacs-light-scent-lavender",
    "productId": "Dreft_Detergent_Pacs_Lightly_Scented",
    "productName": "Dreft Detergent Pacs",
    "reviewId": "271608387",
    "title": "This is a good product",
    "text": "dggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggg",
    "rating": 5,
    "author": "guest",
    "date": "2025-12-09T15:02:20.000+00:00",
    "lastModifiedTime": "2026-01-09T07:21:11.000+00:00",
    "isFeatured": false,
    "isRecommended": true,
    "helpful": 0,
    "notHelpful": 0,
    "totalFeedback": 0,
    "helpfulness": 0,
    "incentivizedReview": false,
    "hasMedia": false,
    "mediaCount": 0,
    "moderationStatus": "APPROVED",
    "userLocation": null,
    "pros": null,
    "cons": null
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather consumer insights for product development.
- **Competitive Intelligence**: Monitor competitor products and customer feedback.
- **Price Monitoring**: Track pricing trends and changes over time.
- **Content Aggregation**: Compile reviews for publication or analysis.
- **Academic Research**: Study consumer behavior and sentiment.
- **Business Automation**: Automate data collection for strategic planning.

## Installation and Usage

1. Search for "Dref Reviews Parser" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters.
4. Click "Start" to begin extraction.
5. Monitor progress in the log.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The output is structured in JSON format, containing fields such as `productUrl`, `productId`, `productName`, `reviewId`, `title`, `text`, `rating`, `author`, `date`, and more. This ensures easy integration with data analysis tools and platforms.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!