# CColon-Webcrawler

CColon Webcrawler is a software developed by the CColon-team in the context of the lecture "Softwareprojekt" by the University of Konstanz in the summer term 2016.

Its goal is to download news-article (and only news-article) multiple sites given by multiple URLs.

It relies heavily under [Scrapy 1.1](http://doc.scrapy.org/en/1.1/).

## Notes, Links & Classes

 * [Thinking Process](Thinking_process)
 * [Logging](Logging)
 * [Database System](database_system)
 * [IDE](ide)
 * [Output](Output)
 * [Configuring the newscrawler](Configuration)

## Files

Our file structure has a simple file-hierarchy.
Classes should only rely on classes which are stored in the same or child-directories.

 * `.gitignore`
 * `README.md`
 * `initial.py` (the initial starting-script)
 * [`init-db.sql`](database_system) (Basic DB setup file)
 * `input_data.json` (the input file containing the crawling-urls)
 * `newscrawler.cfg` (e.g. MySQL & file-path configuration)
 * `scrapy.cfg` (Scrapys unextended configuration)
 * `newscrawler/`

    * `__init__.py` (*empty* \[1\])
    * [`config.py`](file_newscrawler_config) (Reading and parsing the config files (normally *input\_data.json* and *newscrawler.cfg*))
    * `helper.py` (Helper class, containing objects of classes in helper\_classes\/ for passing to the crawler-spiders)
    * `crawler/` (containing mostly basic crawler-logic and scrapy-functionality)

        * `__init__.py` (*empty* \[1\])
        * `items.py` (Scrapys items-functionality, not implemented)
        * `pipelines.py` (Scrapys pipelines-functionality, not implemented)
        * `setting.py` (Scrapys projects-settings file)
        * `spiders/` (The basic crawlers)

            * `__init__.py` (*empty* \[1\])
            * `Crawler.py` (*normal* href-following crawler)
            * `SitemapCrawler.py` (crawler reading the sitemaps via robots.txt)

    * `helper_classes/`

        * `__init__.py` (*empty* \[1\])
        * `download.py` (Basic downloading functionality)
        * `heuristics.py` (Article-recognisation heuristics)
        * `url_extractor.py` (URL-Extraction-helper)

## Basic setup & dependencies

__This Crawler is written in Python 2.7 and depends on the current (1.1) Version of scrapy, which is as well written in Python 2.7. Therefore, on some systems you have to use__ `pip2.7` __instead of__ `pip` __and__ `python2.7` __instead of__ `python` __(or similar).__

You need to install scrapy as an dependency (needs sudo):

```
$ pip install scrapy
```

The mysql.connector is a dependency of the DatabaseStorage pipeline (needs sudo):
```
$ apt-get install python-mysql.connector
```

Next clone the repository and switch into the directory:

```
$ git clone https://bitbucket.org/sciplore/ccolon_newscrawler.git
$ cd ccolon_newscrawler/newscrawler
```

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

After you set up your sites, you should take a look in the configuration-file, `./newscrawler.cfg`. Any further options should be documented there.

Afterwards you can run by executing `initial.py`:

```
$ python initial.py
```

# Comments & References

\[1\]: These files are empty but required because otherwise python would not recognize these directories as packages.
