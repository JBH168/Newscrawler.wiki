# Anti-crawling Issues

This article shares our experience with anti-crawling issues such as blocking.

As we were testing the crawler without providing an useragent and with ignoring robots.txt in the `newscrawler.cfg`, we experienced some issues:

On faz.net, the RecursiveCrawler got stuck in a loop of ?temp-pages that seem to be a trap for spiders that do not obey the robots.txt.

When we increases the

```
# Maximum number of active requests per domain
# default: 4
CONCURRENT_REQUESTS_PER_DOMAIN=4
```
in the `newscrawler.cfg` to 40, zeit.de could not handle the high number or requests and blocked our IP for 24h.

## What is the current state? ##

The good news are:
With the right settings, we were never experiencing issues again. 

For the case that such a trap of ?temp-pages would occur again in the future, we implemented a filter for urls.

Just add some part of the trap urls name to the `newscrawler.cfg`:

```
# urls which match the following regex are ignored for recursive crawling
# default: ""
ignore_regex = ""
```

If you are experiencing any other anti-crawling issues, read the [Scrapy docs](http://doc.scrapy.org/en/latest/topics/practices.html#avoiding-getting-banned) or search the web to find a solution for it.


