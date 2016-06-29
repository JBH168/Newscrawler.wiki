# Spiders

This page informs you about the available spiders and when they should be used.

The default spider is set in the config file's section Crawler, which to date is the [recursiveCrawler](file_recursiveCrawler).

## [rssCrawler](file_rssCrawler)

The rssCrawler crawls a page's rss feed

This crawler should be used whenever it is important to **update** an already existing database with the latest articles. Since only the latest articles are listed in the rss feed, this crawler should be executed at a high frequency (daemonize).

## [sitemapCrawler](file_sitemapCrawler)

The sitemapCrawler crawls a page's sitemap.

This crawler should be used whenever possible, as it is very efficient.

## [recursiveCrawler](file_recursiveCrawler)

The recursiveCrawler crawls a page by recursively following links.

This crawler should be used whenever the sitemapCrawler fails, as it is less efficient.

## [recursiveSitemapCrawler](file_recursiveSitemapCrawler)

The recursiveSitemapCrawler crawls a page's sitemap and follows all links recursively. It basically combines the sitemapCrawler and the recursiveCrawler into one crawler.

This crawler should be used whenever it is important to crawl as many articles as possible.