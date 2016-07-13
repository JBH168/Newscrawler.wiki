# RssCrawler.py

This class is a scrapy Spider.

## Functionality

This spider starts on the given url, extracts the site's rss feed, parses the found feed and crawls every link within it, meaning the crawler will test every link in the sitemap on being an article and passes it to the pipeline if the result is positive.

## Requirements

This spider should work on any given webpage that contains a valid href to a valid xml feed (rss).

## Reliability

The spider finds only those articles that are listed in the xml feed.

## When to use

This spider is about as efficient as the sitemap crawler, though it usually crawls a much smaller xml feed that only contains the latest articles. Thus this crawler should be used whenever it is important to update an already existing database with the latest articles.

Since only the latest articles are listed in the rss feed, this crawler should be executed at a high frequency (daemonize).
