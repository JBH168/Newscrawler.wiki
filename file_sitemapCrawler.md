# sitemapCrawler.py

This class is a scrapy SitemapSpider.

## Functionality

This spider extracts and crawls the domains' sitemap from (subdomain.)*domain.topleveldomain/robots.txt, meaning the crawler will test every link in the sitemap on being an article and passes it to the pipeline if the result is positive.

## Requirements

This spider should work on any given webpage that does have a robots.txt and lists a valid link to a valid sitemap within it.

## Reliability

The spider finds every article that is listed in the sitemap. There's no guarantee though that every published article is listed in the sitemap.

## When to use

This spider is pretty fast for crawling an entire domain. Thus, it should be used whenever possible.