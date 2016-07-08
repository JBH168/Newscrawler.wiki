# recursiveSitemapCrawler.py

This class is a scrapy SitemapSpider.

## Functionality

This spider extracts and crawls the domains' sitemap from (subdomain.)*domain.topleveldomain/robots.txt, then recursively crawls all hrefs if the hrefs do not match the ignoreRegex set in the .json file or any of the ignoreFileExtensions set in the .cfg file.

At last, it tests the response on being an article and passes it to the pipeline if the result is positive.

## Requirements

This spider should work on any given webpage that does have a robots.txt and lists a valid link to a valid sitemap within it.

## Reliability

The spider finds every article that is listed in the sitemap and every article that can be accessed by following links that do not point to off-domain-pages from any of those pages.

This crawler might find the most articles of all the crawlers.

## When to use

This spider is about as slow as the recursive crawler since it crawls a lot of hrefs that point to invalid pages, off-domain-pages and already crawled pages. It might find more articles than any other crawler and should only be used if completeness is the most important.