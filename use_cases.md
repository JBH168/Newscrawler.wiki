# Use Cases #

This article explains how to use the crawler in the two most common cases:
## 1. Initial Crawl ##
The aim of the initial crawl is to retrieve all news-articles of the server.

To do so, fill the `input_data.hjson` with your urls. If you want, you can overwrite the default heuristics or crawler as described in the [`input_data.hjson`-Section of the Configuration page](Configuration#markdown-header-input_datahjson).

## 2. Extend with new articles ##
This Use Case explains how to keep the crawled articles updated with those that are published lately.

To download only the latest articles, the RSS-Crawler should be used. It is designed as a daemon, which means that the RSS-Crawler downloads the feed of the page and is sleeping afterwards to repeat crawling after a specific time.

For more information about our RSS Crawler see [here](project_files/rss_crawler).

If you want to crawl some urls at the same intervall, just create an additional array-object in `input_data.hjson` with `"crawler": "RssCrawler"` and `"daemonize": 3600` or any other default time in seconds.

If you want some urls to be crawled more frequently, add them as objects to `input_data.hjson`.

For more information see the the [`input_data.hjson`-Section of the Configuration page](Configuration#markdown-header-input_datahjson).

