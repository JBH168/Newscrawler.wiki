# Heuristics for article detection

This project file about the heuristics helper class corresponds to the [[Heuristics]-Section of the Configuration page](../Configuration#markdown-header-heuristics-section).

The goal of the heuristics is to detect whether a site is a news-article or not.

Currently there are four heuristics implemented:

 * `og_type`
 * `linked_headlines`
 * `self_linked_headline`
 * `is_not_from_subdomain`

All of them are in use right now except `is_not_from_subdomain`.

Heuristics in general get as input-parameters two objects:

 1. [`scrapy.http.Response`](http://doc.scrapy.org/en/latest/topics/request-response.html#scrapy.http.Response) - The scrapy-object of a response to a request for a website.
 2. `site_object` - An object containing the base-url (subdomain.domain.tld) and some all enabled heuristics.

A heuristic must return one of the following types: int, float, string, bool.
Now for each heuristic can be set, which value it should be except for the bool.

For example on ints one can set `<=50`. Then the returned value of the heuristic must be below or equal 50 so the article passes the heuristic.

An article must pass all enabled heuristics so a website passes the article-detection-test.
If one heuristic is not passed, the site will be detected as non-article.

Heuristic-settings can be changed for every site in the `input_data.json` as described [here](Configuration). The default-settings are set in the `newscrawler.cfg`.

A good default-combination for all sites is the usage of `og_type` and  `linked_headlines`.
By the way, `og_type` should always be used, as it is a minimum requirement and used an all tested sites.

## og_type

__Assumption:__ On every newssite [`og:type`](http://ogp.me/) is set to article if the website is an article or something similar to an article.

__Idea:__ A website must contain `<meta property="og:type" content="article">`.

__Implementation:__ Return True if `og:type` is `article`, otherwise False.

__Outcome:__ In fact, every news-website uses this "tagging". So this is a minimum requirement. The problem is, that some websites also tag news-category-sites as single articles. For example http://www.zeit.de/kultur/literatur/index is tagged as article, but is not an article. These sites must still be filtered out.

## linked_headlines

__Assumption:__ If a site contains mostly linked headlines, it is just a news-aggregation of multiple articles, thus not a real article.

__Idea:__ Check how many `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<h5>` and `<h6>` are on a site and how many of them contain an `<a href>`.

__Implementation:__ Return a ratio: linked-headlines divided by headlines.

__Outcome:__ News aggregation-sites normally contain a linked-headlines ratio near 1. These will successfully be filtered out. Some sites will still remain. _This heuristic still needs testing.__

## self_linked_headlines

__Assumption:__ Links to other sites in headlines are mostly editorial, so only if a linked headlines mostly link to subsites, its a news-aggregation-site.

__Idea:__ Same as linked_headlines, but just count headlines linked to the same domain.

__Implementation:__ Return a ratio: linked-to-same-domain-headlines divided by headlines.

__Outcome:__ _Not tested._

## is_not_from_subdomain

__Assumption:__ Subdomains are mostly blogs or logins. Blogs may still contain `og:type=article`, but are not real "articles".

__Idea:__ Do not download files from (other) subdomains as the starting-domain.

__Implementation:__ Return True if not from (another) subdomain.

__Outcome:__ If the site heavily uses subdomains, for example for categories, this heuristic will fail. So this heuristic should only used on websites where one is sure, that subdomains do not contain articles.
