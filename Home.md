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
