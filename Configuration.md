# Configuring the newscrawler

## Table of Contents
[TOC]

The newscrawler has extensive configuration possibilites.
The newscrawler needs two configuration files:

An ([ConfigParser-parsable](https://docs.python.org/2/library/configparser.html))
cfg file and a [human readable](http://hjson.org/) JSON-Input-File.

The default location of the files is in the root-folder of the project, the cfg-file is by default named `newscrawler.cfg` and the input-JSON-file is called `input_data.hjson`.
Executing the crawler with another cfg-file is possible by passing the cfg-file-location as first argument:

```
$ python ./initial.py ../../another_newscrawler.cfg
```

The location of the `input_data.hjson` file can be changed in the cfg-file.
The section `[Files]` provides an option called `URLInput` for doing so.
So if the JSON-filepath needs to be changed, the config-file needs to contain something like this:

```
[Files]
url_input = ../../another_input_data.json
```

# The configuration-files

As mentioned before, the newscrawler needs two configuration-files, by default called `newscrawler.cfg` and `input_data.hjson`, both located in the root-dir.

## newscrawler.cfg

The newscrawler-file contains the configuration for crawler-specific settings, default settings for all sites, database configuration, scrapy-configuration.

It's parsed by the [ConfigParser-Module](https://docs.python.org/2/library/configparser.html) provided by default by python.

The basic design of it is

```
[section_name]

option_name = value
```

*Options in different sections are different options!*
All values are parsed by [ast.literal_eval](https://docs.python.org/2/library/ast.html#ast.literal_eval). So if options have to be special data-types (array, dict, bool) they have to be submitted in correct python-syntax.

Examples:

```python
[test_section]

# Booleans
# (bools in python have to be uppercase first)
bool_string = true # This would become a string, because it is not uc-first.
bool_bool = True   # This would become a bool with value True.

# Dicts
dict_string = {"test_1" : True, "test_2" : true} # This would become a string, because of an ValueError: Malformed String. The reason is that test_2s true is written wrong.
dict_dict = {"test_1" : True, "test_2" : 1.1}    # This would become a dict where test_1 is bool (True) and test_2 is float (1.1)

# Strings
string_bool = True          # This would become a bool.
string_string = true        # This would become a string.
string_string_True = "True" # This would become a string as well. The quotation-marks will be stripped.

```


### `[General]`-Section

The general-section provides some general settings, not bound to a specific part of the newscrawler.

#### `python_command` (string)

The python-command for executing other python programs from the command line.

Default: `python_command = python`

### `[Crawler]`-section

The crawler section provides the default-settings for all sites.
These settings can often be overwritten per site in the `input_data.hjson`.
For further information check the documentation of the `input_data.hjson` below this chapter on this site.

#### `default` (string)

The default crawler to be used.
Possibilities: RecursiveCrawler, RecursiveSitemapCrawler, RssCrawler, SitemapCrawler

[Explained here](https://bitbucket.org/sciplore/ccolon_newscrawler/wiki/Spiders)

Default: `default = SitemapCrawler`


#### `fallbacks` (dict containing strings)

All crawlers offering a checking first check if they work on the specified site. If a site fails this check, the fallback will be checked. If the site also fails the check, the fallback of the fallback will be used.

This variable defines the fallbacks for the crawler in a dict. The key is the failing crawler and the value is the fallback-crawler.

Default: 

```
fallbacks = {
    "RssCrawler": None,
    "RecursiveSitemapCrawler": "RecursiveCrawler",
    "SitemapCrawler": "RecursiveCrawler",
    "RecursiveCrawler": None,
    "Download": None
    }
```

#### `hours_to_pass_for_redownload_by_rss_crawler` (int)

RSS-Crawlers are often run as a daemon. So if a site remains a long time in the RSS-file and should not downloaded for a specified amount of time, this time can be set here.

Default: `hours_to_pass_for_redownload_by_rss_crawler = 6`

#### `number_of_parallel_crawlers` (int)

The number of threads to start. Every thread downloads one site. As soon as one thread terminates, the next site will be downloaded until finished.

Default: `number_of_parallel_crawlers = 5`

#### `number_of_parallel_daemons` (int)

The number of daemons to run. Every daemon is another thread, but running in a loop. As soon as one daemon terminates, the next site in the queue will be started.

This is additional to `number_of_parallel_crawlers`.

Default: `number_of_parallel_daemons = 10``

#### `ignore_file_extensions` (string)

URLs which end on any of the following file extensions are ignored for recursive crawling

Default: `ignore_file_extensions = "(pdf)|(docx?)|(xlsx?)|(pptx?)|(epub)|(jpe?g)|(png)|(bmp)|(gif)|(tiff)|(webp)|(avi)|(mpe?g)|(mov)|(qt)|(webm)|(ogg)|(midi)|(mid)|(mp3)|(wav)|(zip)|(rar)|(exe)|(apk)|(css)"`

#### `ignore_regex` (string)

URLs which match the following regex are ignored for recursive crawling.

Default: `ignore_regex = ""`


#### `sitemap_allow_subdomains` (bool)

Crawl the sitemaps of subdomains (if sitemap is enabled)
If True, any SitemapCrawler will try to crawl on the sitemap of the given domain including subdomains instead of a domain's main sitemap.
e.g. if True, a SitemapCrawler to be started on https://blog.zeit.de will try to crawl on the sitemap listed in http://blog.zeit.de/robots.txt. If not found, it will fall back to the False setting.
if False, a SitemapCrawler to be started on https://blog.zeit.de will try to crawl on the sitemap listed in http://zeit.de/robots.txt

Default: `sitemap_allow_subdomains = True`


### `[Heuristics]`-Section

This section provides the default-settings on [heuristics](project_files/newscrawler_helper_classes_heuristics) and how they should be used.
These settings are often overwritten per site in `input_data.hjson`.

#### `enabled_heuristics` (dict, containing mixed types)

This option sets the default settings on how which heuristics should be used on sites not overwriting these settings.
It is a dict containing as key the heuristic-name which should be enabled (disabled should just not be listed here).
The value can - depending on the heuristic - be bool, string, int, float.

 * When a heuristic provides a boolean (like the `og_type`) heuristic, just add `"og_type": True` to the dict to enable the heuristic. The site will pass the heuristic if the method `og_type` returns `True`. **Do not add a bool-heuristic like this:** `"og_type": False`. This will result in disabling the heuristic.
 * If a heuristic provides a string, add `"string_heuristic": "matched_value"` to the dict. This way, if the return of `string_heuristic` matches `matched_value`, the site will pass otherwise not.
 * If a heuristic provides a float (like `linked_headlines`) or an int, there are multiple possibilities to handle this:

     * `"linked_headlines": "0"`, `"linked_headlines": "=0"`, `"linked_headlines": 0`: If `linked_headlines` matches the value (here `0`) the site will pass the test, otherwise fail.
     * `"linked_headlines": "<1.4"`: If `linked_headlines` is lower than the value (here lower `1.4`) the site will pass the test, otherwise fail.
     * `"linked_headlines": ">1"`: If `linked_headlines` is higher than the value (here higher `1`) the site will pass the test, otherwise fail.
     * `"linked_headlines": "<=1.3"`: If `linked_headlines` is lower or equal the value (here lower or equal `1.3`) the site will pass the test, otherwise fail.
     * `"linked_headlines": ">=2"`: If `linked_headlines` is higher or equal the value (here higher or equal `2`) the site will pass the test, otherwise fail.
     * **Do not put spaces between** `<`**,** `>`**,** `<=`**,** `>=` **or** `=` **and the number!**

**Enabled heuristics can be tested but still ignored if `pass_heuristics_condition` is set without the heuristic.**

Available heuristics are methods in the class `heuristics` in the file `./newscrawler/helper_classes/heuristics.py`.

Default: `enabled_heuristics = {"og_type": True, "linked_headlines": "<=0.65", "self_linked_headlines": "<=0.56"}`

#### `pass_heuristics_condition` (string)

This is a string which will be evaluated by the program.
It may contain any heuristics-name (e.g. `og_type`, `overwrite_heuristics`), `and`, `or`, `(`, `)` and `not`.
After all heuristics are tested and returned `True` or `False`, this condition will be checked.

So it is possible to combine heuristics that must match together and not every condition has to return `True`.

Default: `og_type and (self_linked_headlines or linked_headlines) `

#### `min_headlines_for_linked_test` (int)

This option is for the `linked_headlines`-heuristic.
It cannot be overwritten by `input_data.hjson`.

The heuristic `linked_headlines` checks for the ratio of headlines containing a link and headlines on a site.
This option disables the heuristic (and let sites automatically pass the test) if these sites have less than this number of headlines on the site.

Default: `min_headlines_for_linked_test = 5`


### `[Files]`-Section

This section contains links to files needed to run the crawler.

#### `relative_to_start_processes_file` (bool)

Paths: toggles relative paths to be relative to the start_processes.py script (True) or relative to this config file (False)
This does not work for this config's 'Scrapy' section which is always relative to the dir the start_processes.py script is called from

Default: `relative_to_start_processes_file = True`

#### `url_input` (string)

The location of the `input_data.hjson` file.

Default: `url_input = ./input_data.hjson`

#### `local_data_directory ` (string)

The savepath of the files which will be downloaded. The save-path provides many the following interpolation options:

| Interpolation-String                | Meaning                                                                                                                                                                                                                                                                                                                                                              |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `%time_downloaded(<code>)`          | Current time at download. Will be replaced with `strftime(<code>)` where `<code>` is a string, further explained [here](https://docs.python.org/2/library/datetime.html#strftime-and-strptime-behavior).                                                                                                                                                                 |
| `%time_execution(<code>)`           | The time, when the crawler-execution was started. Will be replaced with `strftime(<code>)` where `<code>` is a string, further explained [here](https://docs.python.org/2/library/datetime.html#strftime-and-strptime-behavior).                                                                                                                                                |
| `%timestamp_download`               | Current time at download (unix-timestamp).                                                                                                                                                                                                                                                                                                                           |
| `%timestamp_execution`              | The time, when the crawler-execution was started (unix-timestamp).                                                                                                                                                                                                                                                                                                   |
| `%domain`                           | The domain of the crawled file not containing any subdomains (not including www as well)                                                                                                                                                                                                                                                                             |
| `%appendmd5_domain(<size>)`         | appends the md5 to %domain(<<size> - 32 (md5 length) - 1 (_ as separator)>) if domain is longer than <size>                                                                                                                                                                                                                                                                                                                          |
| `%md5_domain(<size>)`               | First `<size>` chars of md5 hash of %domain.                                                                                                                                                                                                                                                                                                                           |
| `%full_domain`                      | The domain including subdomains.                                                                                                                                                                                                                                                                                                                                     |
| `%url_directory_string(<size>)`     | The first `<size>` chars of the directories on the server (e.g. `http://panamapapers.sueddeutsche.de/articles/56f2c00da1bb8d3c3495aa0a/` would evaluate to `articles_56f2c00da1bb8d3c3495aa0a`, but stripped to `<size>` chars), no filename                                                                                                                             |
| `%md5_url_directory_string(<size>)` | First `<size>` chars of md5 hash of %url_directory_string(<size>) |
| `%url_file_name(<size>)`            | First `<size>` chars of the file name (without type) on the server (e.g. `http://www.spiegel.de/wirtschaft/soziales/ttip-dokumente-leak-koennte-ende-der-geheimhaltung-markieren-a-1090466.html` would evaluate to `ttip-dokumente-leak-koennte-ende-der-geheimhaltung-markieren-a-1090466`, stripped to <size> chars). No filenames (indexes) will evaluate to index. |
| `%md5_url_file_name(<size>)`        | First `<size>` chars of md5 hash of %url_file_name.                                                                                                                                                                                                                                                                                                                    |
| `%max_url_file_name`                | First x chars of %url_file_name, so the entire savepath has a length of the max possible length for a windows file system (260 characters - 1 `<NUL>`).                                                                                                                                                                                                                |

Default: `local_data_directory = ./data/%time_execution(%Y)/%time_execution(%m)/%time_execution(%d)/%appendmd5_full_domain(32)/%appendmd5_url_directory_string(60)_%appendmd5_max_url_file_name_%timestamp_download.html`

#### `format_relative_path`

Toggles whether leading './' or '.\' from above local_data_directory should be removed when saving the path into the Database

True: `./data` would become `data`

Default: `format_relative_path = True`

### `[Database]`-Section

This section contains the options to set the connection to a MariaDB / MySQL-database.
*As you may see here are often no default values given. And we guess you know why. ;-)*

#### `host` (string)

The host of the database.

Default: `host = localhost`

#### `port` (int)

The port the MariaDB / MySQL-server is running on.

Default: `port = 3306`

#### `db` (string)

The database, the newscrawler should use.

Example: `database = newscrawler`

#### `username` (string)

The username to connect to the database.

Example: `username = user_having_access_to_newscrawler_database`

#### `password` (string)

The password matching the user to connect to the database.

Example: `password = 123456`

### `[Scrapy]`-Section

This section is a replacement for the [settings.py](http://doc.scrapy.org/en/1.1/topics/settings.html#built-in-settings-reference) provided by scrapy.
You can just paste all the scrapy-settigns here.
A list of options can be found [here](http://doc.scrapy.org/en/1.1/topics/settings.html#built-in-settings-reference).
*These settings will be applied to all crawlers.*



## input_data.hjson

This file contains the urls of the sites where the crawers should start from.
In this file you can set site-specific settings, e.g. which heuristic should be used on which site.

The format of this JSON-file looks like this (and pay attention: This is JSON, not python. So booleans are `true` and `false`, not `True` and `False`):

```js
# This is a HJSON-File, so comments and so on can be used!
# Furthermore this is first of all the actual config file, but as default just filled with examples.
{
  # Every URL has to be in an array-object in "base_urls".
  # The same URL in combination with the same crawler may only appear once in this array.
  "base_urls" : [
    {
      # Start crawling from faz.net
      "url": "http://www.faz.net/",

      # Overwrite the default crawler and use th RecursiveCrawler instead
      "crawler": "RecursiveCrawler",

      # Because this site is weirt, use the
      # meta_contains_article_keyword-heuristic and disable all others because
      # overwrite will merge the defaults from "newscrawler.cfg" with
      # this
      "overwrite_heuristics": {
        "meta_contains_article_keyword": true,
        "og_type": false,
        "linked_headlines": false,
        "self_linked_headlines": false
      },
      # Also state that in the condition, all heuristics used in the condition
      # have to be activated in "overwrite_heuristics" (or default) as well.
      "pass_heuristics_condition": "meta_contains_article_keyword"
    },
    {
      # zeit.de has a blog which we do not want to crawl
      "url": "http://www.zeit.de",

      "overwrite_heuristics": {
        # because we do not want to crawl that blog, disable all downloads from
        # subdomains
        "is_not_from_subdomain": true
      },
      # Update the condition as well, all the other heuristics are enabled in
      # newscrawler.cfg
      "pass_heuristics_condition": "is_not_from_subdomain and og_type and self_linked_headlines and linked_headlines"
    },
    {
      # nytimes.com should run pretty well with default config:
      "url": "http://www.nytimes.com/"

      # to create an additional RssCrawler daemon for this site that runs every hour, we could either use
      # "additional_rss_daemon": 3600
      # or create an additional array-object with "crawler": "RssCrawler" and "daemonize": 3600
      # it is not possible to create an additional_rss_daemon for a daemonized array-object
    }
  ]
}

```

So basically the JSON-files has to contain an array called "base_urls".
This object contains arrays containing objects. These objects must / can contain information or settings for the site as described here:

### url (string, required)

The url a crawler should start from. It is not possible to set a default-value for this in the newscrawler.cfg.

Example: `"url": "http://example.com"`.

If [Download](file_download_crawler) is used, this may also be a list of urls (list of strings).

Example: `"url": ["http://example.com/1", "http://example.com/2"]`.

### crawler (string, optional)

The crawler which should be used for this site. Default is set in newscrawler.cfg.

Currently possible values are: `sitemap` and `recursive`.

Example: `"crawler": "sitemap"`

### overwrite_heuristics (object, optional)

The heuristics to detect articles which should (not) be used for crawling this site.
If not mentioned in this object but enabled in the config-file, a heuristic will still be checked.

Examples / Scenario:

 * `og_type` is enabled by default. `"overwrite_heuristics": {"og_type": false}` disables it for a specific site.
 * `og_type` is disabled by default. `"overwrite_heuristics": {"og_type": true}` enables it for a specific site.
 * `linked_headlines` has a default value of `"<=0.5"`. `"overwrite_heuristics": {"og_type": "<=0.3"}` changes it to `"<=0.3"` for a specifc site.

### pass_heuristics_condition (string, optional)

Overwrite pass_heuristics_condition from the default config per site.
