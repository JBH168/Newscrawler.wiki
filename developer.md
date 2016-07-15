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

\[1\]: These files are empty but required because otherwise python would not recognize these directories as packages.
