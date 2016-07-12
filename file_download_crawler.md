# download_crawler.py

This class is a scrapy Spider.

## Functionality

All this spider does is crawling the specified urls. For this crawler, the input .json file can contain a list of urls to crawl.

As long as the crawled page is a standard html file, it is passed to the pipeline.

## Requirements

This spider should work on any given url.

## When to use

Only when an exact page is needed; for testing purposes mostly.