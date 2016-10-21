# Basic setup

This is a basic setup, made for people who know what they do (and know all the terms used here).
If you don't know what you do or this setup is not detailed enough, check out this one [here](Setup - Basic).

## Basic setup & dependencies

_For a longer setup-walkthrough (for linux) view [here](Setup.md)._

__This Crawler is written in Python 2.7 and depends on the current (1.1) Version of scrapy, which is as well written in Python 2.7. Therefore, on some systems you have to use__ `pip2.7` __instead of__ `pip` __and__ `python2.7` __instead of__ `python` __(or similar).__

Dependencies:

 * [pip: Scrapx](http://scrapy.org) ([Installation guide](http://doc.scrapy.org/en/1.1/intro/install.html))
 * [pip: mysql-connector-python, pip: MySQL-python](https://dev.mysql.com/downloads/connector/python/) ([Installation guide](https://dev.mysql.com/doc/connector-python/en/connector-python-installation.html))
 * [pip: future](https://pypi.python.org/pypi/future)
 * [pip: hjson](https://hjson.org/)
 * [MariaDB](https://mariadb.org/) ([Installation guide](https://mariadb.com/kb/en/mariadb/binary-packages/)) or [MySQL-Server](https://dev.mysql.com/downloads/mysql/) ([Installation guide](https://dev.mysql.com/doc/refman/5.7/en/installing.html))

After installing these dependencies:

```
$ git clone https://github.com/JBH168/ccolon_newscrawler.git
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
