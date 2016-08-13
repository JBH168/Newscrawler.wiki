Documentation of some demo crawls.

### System 1 ###
**System**:  
OS: Windows 10, 64 bit  
CPU: Intel Core i7-3612QM (4x 2.1 GHz)  
RAM: 8 GB  
Terminal: Bash on Ubuntu on Windows

**Network**: 1&1 - 16k down, 1k up

Version: 2a89860556d929ea9728a9c6cc06670578063f56

* `SitemapCrawler` on `der-postillon.com` with `CONCURRENT_REQUESTS_PER_DOMAIN=4`:  
   Downloaded pages: 3000  
   Time needed: 9 minutes

* `SitemapCrawler` on `der-postillon.com` with `CONCURRENT_REQUESTS_PER_DOMAIN=16`:  
   Downloaded pages: 3000  
   Time needed: 11 minutes

* `RecursiveCrawler` on `der-postillon.com` with `CONCURRENT_REQUESTS_PER_DOMAIN=4`:  
   Downloaded pages: 4142  
   Time needed: 18 minutes  
   Time needed for the first 3000 pages: 13 minutes



### System 2 ###
**System**:  
OS: Debian GNU/Linux 8  
CPU: Intel(R) Xeon(R) CPU E5-2640 v3 @ 2.60GHz  
RAM: 16 GB

**Network**: University of Konstanz's Network via LAN

Version: 2a89860556d929ea9728a9c6cc06670578063f56

* `SitemapCrawler` on `der-postillon.com` with `CONCURRENT_REQUESTS_PER_DOMAIN=4`:  
   Downloaded pages: 2750
   Time needed: 4 minutes


## Conclusions ##

The recommended CONCURRENT_REQUESTS_PER_DOMAIN depend on your system and network connection. If the number is too high, you might get a lot of retries and dropped pages.