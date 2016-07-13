# recursive_crawler.py

This class is a scrapy Spider.

## Functionality

This spider starts at a given url and then recursively crawls all hrefs if the hrefs do not match the ignore_regex set in the .json file or any of the ignore_file_extensions set in the .cfg file.

At last, it tests the response on being an article and passes it to the pipeline if the result is positive.

## Requirements

This spider should work on any given webpage.

## Reliability

The spider finds every article that can be accessed by following links from the given url that do not point to off-domain-pages.
This spider obviously does not find articles, that aren't linked anywhere on the domain (it may not find some articles listed in the page's sitemap).

## When to use

This spider takes a long time since it crawls a lot of hrefs that point to invalid pages, off-domain-pages and already crawled pages. Thus, it should only be used when the SitemapCrawler fails.
