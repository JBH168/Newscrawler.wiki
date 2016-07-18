# Decision process for RSS Crawler #

We couldn't imagine that the existing News Crawlers (e. g. Google News) download all the news pages including all their subpages (that are articles) each and every time - it would take way too much time. So we wanted to find out whether they have a strategy to skip some pages.

By searching different documentations of existing News Crawlers (from Google News to smaller ones) for a solution we couldn't find any important information or mostly no documentation. So we made contact with the developper of selfoss (https://selfoss.aditu.de/) amongst others - an open source multipurpose rss reader, live stream, mashup and universal web aggregator. The developer's name is Tobias Zeising. He answered that selfoss is based on RSS feeds. Almost all (!) news pages offers a RSS feed in which all new articles are presented as XML. Selfoss loads a feed and checks whether a new entry was added. In this case the single article is added.

So, we decided to try this approach also... and it works :)

More information about our RSS Crawler see [here](project_files/file_rssCrawler).









