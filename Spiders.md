# Spiders

This page informs you about the available spiders and when they should be used.

The default spider is set in the config file's section Crawler, which to date is the [RecursiveCrawler](project_files/recursive_crawler).

## [Download](project_files/download_crawler)

This crawler simply downloads any given url.

## [RssCrawler](project_files/rss_crawler)

The RssCrawler crawls a page's rss feed

This crawler should be used whenever it is important to **update** an already existing database with the latest articles. Since only the latest articles are listed in the rss feed, this crawler should be executed at a high frequency (daemonize).

## [SitemapCrawler](project_files/sitemap_crawler)

The SitemapCrawler crawls a page's sitemap.

This crawler should be used whenever possible, as it is very efficient.

## [RecursiveCrawler](project_files/recursive_crawler)

The RecursiveCrawler crawls a page by recursively following links.

This crawler should be used whenever the SitemapCrawler fails, as it is less efficient.

## [RecursiveSitemapCrawler](project_files/recursive_sitemap_crawler)

The RecursiveSitemapCrawler crawls a page's sitemap and follows all links recursively. It basically combines the SitemapCrawler and the RecursiveCrawler into one crawler.

This crawler should be used whenever it is important to crawl as many articles as possible.
