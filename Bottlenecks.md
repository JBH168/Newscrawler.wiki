This page lists some potential bottlenecks.

You basically have three systems when running this tool:

 1. This crawler
 2. The database system (db)
 3. The website's host you're crawling

All of these three systems or the network connection in between may be a bottleneck. In the following, only the former two systems will be addressed, since there isn't much we can do about latter one.

# Database System #

To analyse if this system is the slowest component, we first have to differentiate between a locally hosted db and an externally hosted db.

In case you hosted your db locally on the same device that is running the crawler itself, look in the crawler section below to determine your bottleneck.

In case the db is hosted externally, your db might be hosted on a server with a lot of traffic or might just not be able to handle the number of requests.
You can easily identify this to be a bottleneck by taking a closer look at the DEBUG log of a crawl.  
(a bunch of pages getting crawled and then *slowly* inserted into the database before crawling further pages)

Apart from moving the db to another device or changing the database system itself, you can't really do much about it.


# The Crawler #

## CPU ##
Your CPU might be a reason that could cause your crawler to slow down it's crawling process.

This can easily identified by e.g. looking at the Windows Task Manager's performance tab's CPU graph. If that graph is close to its max, you found your bottleneck.


## Hard Drive ##
Your hard drive might pose a bottleneck as well, though an unlikely one.

This can easily identified by e.g. looking at the Windows Task Manager's performance tab's hard drive graph. If that graph is close to its max, you found your bottleneck.



# Network #
Another bottleneck might be your network connection which connects all three systems with each other.

This can easily identified by e.g. looking at the Windows Task Manager's performance tab's network graph. If that graph is close to the max of your down- or upstream, you found your bottleneck.