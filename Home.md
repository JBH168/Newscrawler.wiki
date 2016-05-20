# CColon-Webrawler

CColon Wecrawler is a software developed by the CColon-team in the context of the lecture "Softwareprojekt" by the University of Konstanz in the summer term 2016.

It's goal is to download news-article (and only news-article) multiple sites given by multiple URLs.

## Files

 * initial.py
 * scrapy.cfg
 * __newscrawler/__

     - \_\_init\_\_.py
     - [config.py](file_newscrawler_config.md)
     - items.py
     - pipelines.py
     - settings.py
     - __spiders/__

         * SitemapCrawler.py
         * \_\_init\_\_.py
         * crawler.py
         * download.py
         * heuristics.py
         * input.py
         * output.py

## Basic setup & dependencies

You need to install scrapy as an dependency (needs sudo):

```
$ pip install scrapy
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
$ python2.7 initial.py
```

## Logging

Currently everything will be logged to stdout.
Logging will be correctly setup after the config-setup.

For further information read: [https://docs.python.org/2/library/logging.html](https://docs.python.org/2/library/logging.html)

### Usage

```python
import logging

class Test(object):

  def __init(self):
    self.log = logging.getLogger(__name__)

  def test(self):
    self.log.debug("Debug-Message")
    self.log.info("Info-Message")
    self.log.warn("Warning-Message")
    self.log.error("Error-Message")
    self.log.critical("Critical-Message")
```

# [Rejected Ideas](Rejected_Ideas)