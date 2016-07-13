# CColon-Webcrawler

| [<br />I am a developer <br />*(I want to edit the source)*<br />&nbsp;](developer) | [<br />I am a developer <br />*(I want to edit the source)*<br />&nbsp;](user2)  |
|:-:|:-:|
|   |   |

CColon Webcrawler is a software developed by the CColon-team in the context of the lecture "Softwareprojekt" by the University of Konstanz in the summer term 2016.

Its goal is to download news-articles (and only news-articles) of multiple sites.

It relies heavily under [Scrapy 1.1](http://doc.scrapy.org/en/1.1/).

## Notes, Links & Classes

 * [Setup](Setup)
 * [Thinking Process](Thinking_process)
 * [Logging](Logging)
 * [Database System](database_system)
 * [IDE](ide)
 * [Output](Output)
 * [Configuring the newscrawler](Configuration)
 * [Spiders](Spiders)

## Files

Our file structure has a simple file-hierarchy.
Classes should only rely on classes which are stored in the same or child-directories.

 * `.gitignore`
 * [`init-db.sql`](database_system) (Basic DB setup file)
 * `initial.py` (the initial starting-script)
 * `input_data.json` (the input file containing the crawling-urls)
 * `newscrawler.cfg` (e.g. MySQL & file-path configuration)
 * `README.md`
 * `requirements.txt` (simple Python requirements.txt)
 * `single_crawler.py` (A single crawler-manager)
 * `start_processes.py` (**Entry point**, manages all crawlers)
 * `newscrawler/`

    * `__init__.py` (*empty* \[1\])
    * [`config.py`](project_files/newscrawler_config) (Reading and parsing the config files (normally *input\_data.json* and *newscrawler.cfg*))
    * `helper.py` (Helper class, containing objects of classes in helper\_classes\/ for passing to the crawler-spiders)
    * `crawler/` (containing mostly basic crawler-logic and scrapy-functionality)

        * `__init__.py` (*empty* \[1\])
        * `items.py` (Scrapys items-functionality)
        * `pipelines.py` (Scrapys pipelines-functionality, handling database inserts, local storage, wrong HTTP-Codes)
        * [`spiders/`](Spiders) (The basic crawlers)

            * `__init__.py` (*empty* \[1\])
            * [`download_crawler.py`](project_files/download_crawler) A download crawler for testing.
            * [`recursive_crawler.py`](project_files/recursive_crawler) (href-following, recursive crawler)
            * [`recursive_sitemap_crawler.py`](project_files/recursive_sitemap_crawler) (crawler using the sitemap as starting point, then going recursive)
            * [`rss_crawler.py`](project_files/rss_crawler) (RSS-Feed-crawler)
            * [`sitemap_crawler.py`](project_files/file_sitemap_crawler) (crawler reading the sitemaps via robots.txt)

    * `helper_classes/`

        * `__init__.py` (*empty* \[1\])
        * [`heuristics.py`](project_files/newscrawler_helper_classes_heuristics) (article-recognisation heuristics)
        * `parse_crawler.py` (helper class for the crawlers parse-method)
        * `savepath_parser.py` (helper-class for saving files)
        * `url_extractor.py` (URL-Extraction-helper)
        * `sub_classes/`

            * `__init__.py` (*empty* \[1\])
            * `heuristics_manager.py` (class used in heuristics.py for easier configuration lateron)

## Basic setup & dependencies

_For a longer setup-walkthrough (for linux) view [here](Setup.md)._

__This Crawler is written in Python 2.7 and depends on the current (1.1) Version of scrapy, which is as well written in Python 2.7. Therefore, on some systems you have to use__ `pip2.7` __instead of__ `pip` __and__ `python2.7` __instead of__ `python` __(or similar).__

Dependencies:

 * [Scrapy 1.1](http://scrapy.org) ([Installation guide](http://doc.scrapy.org/en/1.1/intro/install.html))
 * [Python MySQL-Connector](https://dev.mysql.com/downloads/connector/python/) ([Installation guide](https://dev.mysql.com/doc/connector-python/en/connector-python-installation.html))
 * [MariaDB](https://mariadb.org/) ([Installation guide](https://mariadb.com/kb/en/mariadb/binary-packages/)) or [MySQL-Server](https://dev.mysql.com/downloads/mysql/) ([Installation guide](https://dev.mysql.com/doc/refman/5.7/en/installing.html))

After installing these dependencies:

```
$ git clone https://bitbucket.org/sciplore/ccolon_newscrawler.git
$ cd ccolon_newscrawler/newscrawler
```

Now the database and the tables have to be added.
Therefore conenct to the database and create a database and execute the `init-db.sql` (provided in the root directory of the project) on the database.


Now setup the input-urls in the file `./input_data.json`.

It has to follow this format:

```json
{
    "base_urls" : [
        { "url": "http://examp.le" },
        { "url": "http://subdomain.examp.le" }
    ]
}
```

So basically a JSON-object containing an Array named "base_urls" containing objects where each of these objects contain a String named "url" which is the base-url of the site.

After you set up your sites, you should take a look in the configuration-file, `./newscrawler.cfg`. There you have to set the correct values in the `[Database]`-Section for allowing the crawler to connect to the database.

**For further documentation on configuring the crawler [check out this site](Configuration).**

Afterwards you can run by executing `start_processes.py`:

```
$ python start_processes.py
```

For resuming a crawl type

```
$ python start_processes.py --resume
```

# Comments & References

\[1\]: These files are empty but required because otherwise python would not recognize these directories as packages.
