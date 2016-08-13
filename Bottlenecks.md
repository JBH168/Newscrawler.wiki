This page lists some potential bottlenecks ordered descending by its probability.

# Database #
Depending on where you host your database, this might be your bottleneck.

If your database is hosted on a server or a computer with a lot of traffic, this most likely will slow your crawling activity down.

In case you hosted your database within the same network (assuming you have a good network connection) or even on the same system, this most likely won't pose a problem for you.

You can easily identify this by taking a closer look at the DEBUG log of a crawl.  
(a bunch of pages getting crawled and then slowly inserted into the database before crawling further pages)


# Network #
Another bottleneck might be your network connection.

This can easily identified by e.g. looking at the Windows Task Manager's performance tab's Network Graph. If that graph is close to the max of your down- or upstream, you found your bottleneck.


# Hard Drive #
Your hard drive might pose a bottleneck as well, though an unlikely one.

This can easily identified by e.g. looking at the Windows Task Manager's performance tab's hard drive Graph. If that graph is close to its max, you found your bottleneck.