[Hktvmall Product Reviews](https://apify.com/getdataforme/hktvmall-product-reviews?fpr=data)

# Hktvmall

Hktvmall is a powerful Apify Actor designed to scrape product reviews from HKTVmall, Hong Kong's largest online shopping platform. It extracts detailed review data, including ratings, comments, and metadata, enabling users to gather valuable insights into customer sentiments and product performance. This tool is essential for businesses, researchers, and analysts seeking reliable, structured data from e-commerce reviews.

## Features

- **Comprehensive Review Extraction**: Scrapes full product reviews, including ratings, titles, bodies, and translations where available.
- **Structured Data Output**: Provides clean, JSON-formatted data with fields like product ID, sentiment, and timestamps for easy analysis.
- **Multi-URL Support**: Handles multiple HKTVmall product URLs in a single run, allowing batch processing.
- **High Reliability**: Built with robust error handling to manage varying page structures and ensure consistent data retrieval.
- **Fast and Efficient**: Optimized for speed, processing reviews quickly while respecting site limits.
- **Translation Support**: Includes translated fields for non-English reviews, enhancing accessibility.
- **Apify Integration**: Seamlessly integrates with Apify's platform for scheduling, monitoring, and exporting results.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | string | Yes | A string containing one or more HKTVmall product URLs to scrape reviews from. Separate multiple URLs with commas or newlines. | "[https://www.hktvmall.com/hktv/en/main/B0158001_S_SD6970129756237_2pcs/p/B0158001_S_SD6970129756237_2pcs](https://www.hktvmall.com/hktv/en/main/B0158001_S_SD6970129756237_2pcs/p/B0158001_S_SD6970129756237_2pcs)" |

## Example Usage

To run the Actor, provide input in JSON format:

```
{
  "Urls": "https://www.hktvmall.com/hktv/en/main/B0158001_S_SD6970129756237_2pcs/p/B0158001_S_SD6970129756237_2pcs"
}
```

Example output:

```
[
  {
    "Product_Name": "FILL GOOD TRASH BAG | 200pcs household trash bag45*50cm | HKTVmall The Largest HK Shopping Platform",
    "Product_Id": "B0158001_S_SD6970129756237_2pcs",
    "Review_Id": "69483f7116610851321a955c",
    "Rating": 2,
    "Title": null,
    "Body": ". \u597d\u8584\uff0c\u597d\u5bb9\u6613\u7a7f\uff0c\u8cb7\u7d30\u5497\uff0c\u4e00\u822c\u3002",
    "Sentiment": null,
    "Section": "",
    "Higher_Topic": null,
    "Granular_Topic": null,
    "Source": "HKTVMall",
    "Full_Review": ". \u597d\u8584\uff0c\u597d\u5bb9\u6613\u7a7f\uff0c\u8cb7\u7d30\u5497\uff0c\u4e00\u822c\u3002",
    "Review_Type": "Product Review",
    "Title_Trans": null,
    "Body_Trans": ". \u597d\u8584\uff0c\u597d\u5bb9\u6613\u7a7f\uff0c\u8cb7\u7d30\u5497\uff0c\u4e00\u822c\u3002",
    "Full_Review_Trans": ". \u597d\u8584\uff0c\u597d\u5bb9\u6613\u7a7f\uff0c\u8cb7\u7d30\u5497\uff0c\u4e00\u822c\u3002",
    "Product_Name_Trans": "FILL GOOD TRASH BAG | 200pcs household trash bag45*50cm | HKTVmall The Largest HK Shopping Platform",
    "Product_Segment": "Tissues, Disposable & Household Products",
    "Gender": "Unisex",
    "Product_Segment2": "Rubbish Bags",
    "Year_Quarter": "2025-Q4",
    "Sub_Brand": "B0158001",
    "Format": "Bag",
    "Country": "Hong Kong",
    "Date": "12-22-2025",
    "Brand": "B0158001",
    "URL": "https://ucapi.comms.hktvmall.com/hktvmall/products/B0158001SD6970129756237_2pcs/reviews/?lang=en&current_page=0&has_image=false&has_reply=false&page_size=10",
    "Crawled_Date": "01-22-2026"
  },
  {
    "Product_Name": "FILL GOOD TRASH BAG | 200pcs household trash bag45*50cm | HKTVmall The Largest HK Shopping Platform",
    "Product_Id": "B0158001_S_SD6970129756237_2pcs",
    "Review_Id": "6968a45b66de8e5374919cca",
    "Rating": 5,
    "Title": null,
    "Body": "good",
    "Sentiment": null,
    "Section": "",
    "Higher_Topic": null,
    "Granular_Topic": null,
    "Source": "HKTVMall",
    "Full_Review": "good",
    "Review_Type": "Product Review",
    "Title_Trans": null,
    "Body_Trans": "good",
    "Full_Review_Trans": "good",
    "Product_Name_Trans": "FILL GOOD TRASH BAG | 200pcs household trash bag45*50cm | HKTVmall The Largest HK Shopping Platform",
    "Product_Segment": "Tissues, Disposable & Household Products",
    "Gender": "Unisex",
    "Product_Segment2": "Rubbish Bags",
    "Year_Quarter": "2026-Q1",
    "Sub_Brand": "B0158001",
    "Format": "Bag",
    "Country": "Hong Kong",
    "Date": "01-15-2026",
    "Brand": "B0158001",
    "URL": "https://ucapi.comms.hktvmall.com/hktvmall/products/B0158001SD6970129756237_2pcs/reviews/?lang=en&current_page=0&has_image=false&has_reply=false&page_size=10",
    "Crawled_Date": "01-22-2026"
  },
  {
    "Product_Name": "FILL GOOD TRASH BAG | 200pcs household trash bag45*50cm | HKTVmall The Largest HK Shopping Platform",
    "Product_Id": "B0158001_S_SD6970129756237_2pcs",
    "Review_Id": "693a1f50976096a587369806",
    "Rating": 1,
    "Title": null,
    "Body": "\u5f88\u8584\uff0c\u6613\u7834",
    "Sentiment": null,
    "Section": "",
    "Higher_Topic": null,
    "Granular_Topic": null,
    "Source": "HKTVMall",
    "Full_Review": "\u5f88\u8584\uff0c\u6613\u7834",
    "Review_Type": "Product Review",
    "Title_Trans": null,
    "Body_Trans": "\u5f88\u8584\uff0c\u6613\u7834",
    "Full_Review_Trans": "\u5f88\u8584\uff0c\u6613\u7834",
    "Product_Name_Trans": "FILL GOOD TRASH BAG | 200pcs household trash bag45*50cm | HKTVmall The Largest HK Shopping Platform",
    "Product_Segment": "Tissues, Disposable & Household Products",
    "Gender": "Unisex",
    "Product_Segment2": "Rubbish Bags",
    "Year_Quarter": "2025-Q4",
    "Sub_Brand": "B0158001",
    "Format": "Bag",
    "Country": "Hong Kong",
    "Date": "12-11-2025",
    "Brand": "B0158001",
    "URL": "https://ucapi.comms.hktvmall.com/hktvmall/products/B0158001SD6970129756237_2pcs/reviews/?lang=en&current_page=0&has_image=false&has_reply=false&page_size=10",
    "Crawled_Date": "01-22-2026"
  }
]
```

## Use Cases

- **Market Research**: Analyze customer feedback to identify trends and preferences in Hong Kong's e-commerce market.
- **Competitive Intelligence**: Monitor competitor products by scraping reviews for insights into strengths and weaknesses.
- **Price Monitoring**: Track product sentiments alongside pricing data for dynamic pricing strategies.
- **Content Aggregation**: Collect reviews for content creation, such as blog posts or social media campaigns.
- **Academic Research**: Gather data for studies on consumer behavior and sentiment analysis in retail.
- **Business Automation**: Automate review collection for dashboards or reporting tools to streamline decision-making.

## Installation and Usage

1. Search for "Hktvmall" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The Actor outputs a JSON array of review objects. Each object includes fields such as Product_Name (full product title), Product_Id (unique identifier), Review_Id (review-specific ID), Rating (numerical score), Body (review text), and metadata like Date, Country, and URL. Translated fields (e.g., Body_Trans) provide English versions where applicable, while fields like Sentiment and Topics are placeholders for future analysis. This structure ensures easy parsing and integration into databases or analytics tools.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!