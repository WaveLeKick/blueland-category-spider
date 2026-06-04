[Blueland Category Spider](https://apify.com/getdataforme/blueland-category-spider?fpr=data)

The Blueland Category Spider is a powerful Apify Actor designed to scrape product information from Blueland's category pages. It extracts key details like titles, prices, badges, and links, enabling efficient data collection for e-commerce analysis. This tool streamlines the process of gathering structured data from Blueland's online store, saving time and effort for users focused on product research and monitoring.

## Features

- **Efficient Scraping**: Quickly extracts product data from specified Blueland category URLs, handling multiple pages seamlessly.
- **Structured Output**: Delivers clean JSON data with fields like title, href, price, badges, and timestamps for easy integration.
- **Flexible Input**: Accepts a list of URLs, allowing targeted scraping of specific categories or product listings.
- **Reliable Performance**: Built on Apify's robust infrastructure, ensuring high uptime and error-resistant operations.
- **Data Quality**: Includes crawled dates and actor/run IDs for traceability and versioning.
- **No Coding Required**: User-friendly interface for non-technical users to configure and run extractions.
- **Scalable**: Supports batch processing of URLs, ideal for large-scale data collection projects.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | Yes (min 1 item) | A list of URLs pointing to Blueland category pages to scrape. Each URL must be a valid HTTP/HTTPS link. | ["[https://www.blueland.com/products/dish-soap-refill-packs?Scent=Fragrance-Free](https://www.blueland.com/products/dish-soap-refill-packs?Scent=Fragrance-Free)"] |

## Example Usage

To run the Blueland Category Spider, provide input in JSON format like this:

```
{
  "Urls": [
    "https://www.blueland.com/products/dish-soap-refill-packs?Scent=Fragrance-Free"
  ]
}
```

The Actor will output data in the following JSON structure:

```
[
  {
    "title": "Dish Soap Refills",
    "href": "https://www.blueland.com/products/dish-soap-refill-packs?Scent=Fragrance-Free",
    "price": "Quick Add",
    "badges": [],
    "crawled_date": "2026-01-14",
    "actor_id": "iddKClVaeEedCghKC",
    "run_id": "6DZCHtUejnueeRb1z"
  }
]
```

## Use Cases

- **Market Research**: Analyze product offerings and pricing trends on Blueland's site to inform business strategies.
- **Competitive Intelligence**: Compare Blueland's products with competitors by extracting detailed listings.
- **Price Monitoring**: Track price changes and availability for specific categories to optimize purchasing decisions.
- **Content Aggregation**: Collect product data for creating catalogs or feeds for e-commerce platforms.
- **Academic Research**: Gather data on sustainable products for studies in environmental science or consumer behavior.
- **Business Automation**: Automate data extraction for inventory management or supplier analysis in retail operations.

## Installation and Usage

1. Search for "Blueland Category Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The output is an array of JSON objects, each representing a product from the scraped category pages. Key fields include:

- `title`: The product name (string).
- `href`: Direct link to the product page (string).
- `price`: Pricing or availability info, such as "Quick Add" (string).
- `badges`: Array of any special labels or tags (e.g., promotions).
- `crawled_date`: Date of extraction in YYYY-MM-DD format.
- `actor_id` and `run_id`: Unique identifiers for the Actor and run instance.

This structured format ensures easy parsing and integration with databases or analytics tools.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!

---