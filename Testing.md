# Config File Testing

Based on: ac3f33dce2a0384e58acfb73211559649d55dae2 (15.07.2016)

Everything, except stated otherwise, tested with the following json file:
```
	{
		"base_urls" : [
			{
			  "url": "http://faz.net"
			},
			{
			  "url": "http://zeit.de"
			},
			{
			  "url": "http://nytimes.com"
			},
			{
			  "url": "http://der-postillon.com"
			}
		]
	}
```

All tests passed with the expected results.


### [General]

* python_command
    * python_command = python
    * python_command = python2
    * python_command = not_working *- not working - exception thrown and/or error logged*

### [Crawler]

* default
    * default = RecursiveCrawler
    * default = RecursiveSitemapCrawler
    * default = RssCrawler
    * default = SitemapCrawler
    * default = Download
    * default = not_working *- not working - exception thrown and/or error logged*
* fallbacks
    * default = SitemapCrawler
        * `fallbacks = {
				"RssCrawler": None,
				"RecursiveSitemapCrawler": "RecursiveCrawler",
				"SitemapCrawler": "RecursiveCrawler",
				"RecursiveCrawler": None,
				"Download": None
			}`
        * `fallbacks = {
			"RssCrawler": None,
			"RecursiveSitemapCrawler": None,
			"SitemapCrawler": None,
			"RecursiveCrawler": None,
			"Download": None
		  }` *not working - exception thrown and/or error logged*
        * `fallbacks = {
			"RssCrawler": None,
			"RecursiveSitemapCrawler": None,
			"SitemapCrawler": SitemapCrawler,
			"RecursiveCrawler": None,
			"Download": None
		  }` *not working - exception thrown and/or error logged*
        * `fallbacks = {
		"RssCrawler": None,
		"RecursiveSitemapCrawler": None,
		"SitemapCrawler": "not_working",
		"RecursiveCrawler": None,
		"Download": None
		  }` *not working - exception thrown and/or error logged*
    * default = RecursiveSitemapCrawler
        * `fallbacks = {
				"RssCrawler": None,
				"RecursiveSitemapCrawler": "SitemapCrawler",
				"SitemapCrawler": "RecursiveCrawler",
				"RecursiveCrawler": None,
				"Download": None
			}`
* hours_to_pass_for_redownload_by_rss_crawler
    * default = RssCrawler
        * hours_to_pass_for_redownload_by_rss_crawler = 0
        * hours_to_pass_for_redownload_by_rss_crawler = 0.1
        * hours_to_pass_for_redownload_by_rss_crawler = 1
        * hours_to_pass_for_redownload_by_rss_crawler = 24
        * hours_to_pass_for_redownload_by_rss_crawler = 26
* number_of_parallel_crawlers
    * number_of_parallel_crawlers = 0 *- not starting any crawlers - user error*
    * number_of_parallel_crawlers = 1
    * number_of_parallel_crawlers = 10
* number_of_parallel_daemons (http://faz.net daemonized)
    * number_of_parallel_daemons = 0 *- not starting any crawlers - user error*
    * number_of_parallel_daemons = 1
    * number_of_parallel_daemons = 10
* ignore_file_extensions
    * ignore_file_extensions = ""
    * ignore_file_extensions = "pdf"
    * ignore_file_extensions = "(pdf)|(docx?)"
* ignore_regex 
    * ignore_regex = ""
    * ignore_regex = ".*"
    * ignore_regex = ".*aktuell.*"
* sitemap_allow_subdomains (on http://shop.zeit.de)
    * default = SitemapCrawler
        * sitemap_allow_subdomains = True
        * sitemap_allow_subdomains = False

### [Heuristics]

The linked_headlines and self_linked_headlines tests are based on a test-dataset.
Therefore the dataset was created from multiple sites with following specifications:

 * Sitemap is existent, only containing real articles
 * og_type tagging is wrong (non-articles are also declared as articles)

Then we ran a recursive crawler only with the `og_type`-heuristic enabled. Also we ran - at the same time on the same site - a sitemap crawler.

We saved the `linked_headlines`-, `self_linked_headlines`-values as well as the URL's of the articles.
Then we checked for all values between 1% and 99% for the false positives and false negatives:

 * false positives: A non-article detected as article by the heuristic
 * false negatives: An article detected as non-article by the heuristic

Then we added the percentage of false positives and false negatives. The values with the lowest percentage were used as "best values" for the heuristics.

### [Files]

all tests with
1. relative_to_initial_file = True
2. relative_to_initial_file = False

* url_input
    * url_input = D:\ccolon_newscrawler\input_data.json
    * url_input = D:/ccolon_newscrawler/input_data.json
    * url_input = D://ccolon_newscrawler/input_data.json
    * url_input = D:\\ccolon_newscrawler\input_data.json
    * url_input = D:\\ccolon_newscrawler/input_data.json
    * url_input = D://ccolon_newscrawler\input_data.json
* local_data_directory
    * all following tests also with
        * \ instead of /
        * D:/ instead of ./
        * D:// instead of ./
        * D:\ instead of ./
        * D:\\ instead of ./
    * local_data_directory = `./data/%time_execution(%Y)/%time_execution(%m)/%time_execution(%d)/%appendmd5_full_domain(32)/%appendmd5_url_directory_string(60)_%appendmd5_max_url_file_name_%timestamp_download.html`
    * local_data_directory = `./data/%time_download(%A)_%time_execution(%A)_%timestamp_download_%timestamp_execution.html`
    * local_data_directory = `./data/%domain(0)_%domain(1)_%domain(20)_%domain(100).html`
    * local_data_directory = `./data/%appendmd5_domain(0)_%appendmd5_domain(1)_%appendmd5_domain(20)_%appendmd5_domain(100).html`
    * local_data_directory = `./data/%md5_domain(0)_%md5_domain(1)_%md5_domain(20)_%md5_domain(100).html`
    * local_data_directory = `./data/%full_domain(0)_%full_domain(1)_%full_domain(20)_%full_domain(100).html`
    * local_data_directory = `./data/%appendmd5_full_domain(0)_%appendmd5_full_domain(1)_%appendmd5_full_domain(20)_%appendmd5_full_domain(100).html`
    * local_data_directory = `./data/%md5_full_domain(0)_%md5_full_domain(1)_%md5_full_domain(20)_%md5_full_domain(100).html`
    * local_data_directory = `./data/%subdomains(0)_%subdomains(1)_%subdomains(20)_%subdomains(100).html`
    * local_data_directory = `./data/%appendmd5_subdomains(0)_%appendmd5_subdomains(1)_%appendmd5_subdomains(20)_%appendmd5_subdomains(100).html`
    * local_data_directory = `./data/%md5_subdomains(0)_%md5_subdomains(1)_%md5_subdomains(20)_%md5_subdomains(100).html`
    * local_data_directory = `./data/%url_directory_string(0)_%url_directory_string(1)_%url_directory_string(20)_%url_directory_string(100).html`
    * local_data_directory = `./data/%appendmd5_url_directory_string(0)_%appendmd5_url_directory_string(1)_%appendmd5_url_directory_string(20)_%appendmd5_url_directory_string(100).html`
    * local_data_directory = `./data/%md5_url_directory_string(0)_%md5_url_directory_string(1)_%md5_url_directory_string(20)_%md5_url_directory_string(100).html`
    * local_data_directory = `./data/%url_file_name(0)_%url_file_name(1)_%url_file_name(20)_%url_file_name(100).html`
    * local_data_directory = `./data/%md5_url_file_name(0)_%md5_url_file_name(1)_%md5_url_file_name(20)_%md5_url_file_name(100).html`
    * local_data_directory = `./data/%max_url_file_name.html`
    * local_data_directory = `./data/%max_url_file_name_%max_url_file_name_%max_url_file_name_%max_url_file_name_%max_url_file_name_%max_url_file_name_%max_url_file_name_%max_url_file_name_%max_url_file_name_%max_url_file_name.html`
    * local_data_directory = `./data/%appendmd5_max_url_file_name.html`
    * local_data_directory = `./data/%appendmd5_max_url_file_name_%appendmd5_max_url_file_name_%appendmd5_max_url_file_name_%appendmd5_max_url_file_name_%appendmd5_max_url_file_name_%appendmd5_max_url_file_name_%appendmd5_max_url_file_name_%appendmd5_max_url_file_name_%appendmd5_max_url_file_name_%appendmd5_max_url_file_name.html`
* format_relative_path
    * format_relative_path = True
    * format_relative_path = False

### [Database]

The database was tested for robustness in the event of erroneous input. 

The following inputs were used, in place of various attributes, for injection handling:

- "drop table CurrentVersions;" 

- "alter table CurrentVersions AUTO_INCREMENT = 1;"

- "rename table CurrentVersions to Fail;"


All of these would result in catastrophic inconsistencies in the database. The results of all tests were the same - the inputs were interpreted as String, and not as SQL statements.

### [Scrapy]

Managed by Scrapy; no need for testing by us




# start_processes.py Testing

Based on: ac3f33dce2a0384e58acfb73211559649d55dae2 (15.07.2016)

### Commands

the following commands are tested for both settings in the config file's File section

* relative_to_initial_file = True
* relative_to_initial_file = False

and start_processes.py is called from various locations within the system

* D://
* D://testing
* D://testing/ccolon_newscrawler
* D://testing/ccolon_newscrawler/newscrawler
* D://somefolder

with the following commands

* start_processes.py --help
* start_processes.py help
* start_processes.py ?
* start_processes.py ./abc.cfg
* start_processes.py D://abc.cfg
* start_processes.py ./abc *- falling back*
* start_processes.py D://abc *- falling back*
* start_processes.py --resume
* start_processes.py --reset-db
* start_processes.py --reset-files
* start_processes.py --reset
* start_processes.py --reset-db --noconfirm
* start_processes.py --reset-files --noconfirm
* start_processes.py --reset --noconfirm
* start_processes.py ./abc.cfg --reset