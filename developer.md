# I am a developer

Hey there!
Likewise as the [user](user), you should get the project running at first:
Therefore we offer you two guides:

 * [Advanced but short](basic_setup)
 * [Not so advanced and detailed](Setup)

## Table of contents
 
  * This site:
    * [Configuration](#markdown-header-configuration)
    * [Program flow](#markdown-header-program-flow)
    * [Files](#markdown-header-files)
    * [Classes](#markdown-header-classes)
   
  * Other sites
    * [Home](Home)
    * [Basic setup](basic_setup)
    * [Detailed setup](Setup)
    * [Configuration](Configuration)
    * [Database system](database_system)
    * [IDE](ide)    
    * [Heuristics](project_files/newscrawler_helper_classes_heuristics)
    * [Logging](Logging)
    * [Output](Output)
    * [Spiders](Spiders)
    * [Testing](Testing)
    * [Thinking process](Thinking_process)
    * [Troubleshooting](troubleshooting)
    * [Demo Crawls](Demo Crawls)
    * [Bottlenecks](Bottlenecks)
    * [Anti-crawling Issues](anti-crawling-issues)

## Configuration

Okay. As of now, you should have the program running.
If you want to edit the source, you should take a look at all the configuration possibilities. Therefore take a look [here](Configuration) and in the files (`input_data.json` and `newscrawler.cfg`).

In general, the default-configuration for all sites is locaded in the `newscrawler.cfg` but many options can be overwritten for each site in the `input_data.json`

## Program flow

Here is an overview of the program flow (this diagram is not an UML-diagram or similar, it is just for clarification on how the program works):

![Program flow](./assets/diagrams/program-diagram.png)

### Starting the crawler

After starting the crawler, subprocesses will be started (depending on the config). For every crawler one will be started - or less if the number of crawlers would be higher than the max threads.

Afterwards in for each crawler `single_crawler.py` will be called. This file manages and sets all the settings for the crawler.

### Scrapy - Spiders

As mentioned before, this project heavily relies on Scrapy 1.1.
Scrapy is an easy modifiable crawler-framework.
The crawler functionality (how the crawler works) is set in the spider directory (`./newscrawler/crawler/spiders/`).

Right now there are multiple spiders implemented. For further information on how which spider works, [read here](Spiders).

These spiders check for heuristics.

### Heuristics

We use multiple heuristics to detect whether a site is an article or not. All these heuristics are (and if you want to add some, these should be as well) located in `./newscrawler/helpers/heuristics.py`.

Heuristics can be enabled and disabled per site, also how heuristics work can be changed per site.

Heuristics must return a boolean, a string, an int or a float.
For each heuristic a value can be set, that must be matched.
More background information about the heuristics can be found [here](project_files/newscrawler_helper_classes_heuristics).

For further documentation, read the [[Heuristics]-Section of the Configuration page](Configuration#markdown-header-heuristics-section).

### Scrapy - Pipelines

Sites that passed the heuristics (from now on called articles) are passed to pipelines. Disabling, enabling and the order of pipelines can be set in in the `[Scrapy]`-section of the `newscrawler.cfg`.

In pipelines, articles can be edited, extracted or (the only thing implemented right now) meta-data can be inserted in the [Database](database_system) and the files on the local storage.

## Files

Our file structure has a simple file-hierarchy.
Classes should only rely on classes which are stored in the same or child-directories (due to the lack of time, we were not able to achieve that in all classes).

 * `.gitignore`
 * [`init-db.sql`](database_system) (Basic DB setup file)
 * `initial.py` (the initial starting-script)
 * [`input_data.hjson`](https://bitbucket.org/sciplore/ccolon_newscrawler/wiki/Configuration#markdown-header-input_datahjson) (the input file containing the crawling-urls)
 * [`newscrawler.cfg`](https://bitbucket.org/sciplore/ccolon_newscrawler/wiki/Configuration#markdown-header-newscrawlercfg) (e.g. MySQL & file-path configuration)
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

\[1\]: These files are empty but required because otherwise python would not recognize these directories as packages.

## Classes

![class diagram](./assets/diagrams/class-diagram.png)
