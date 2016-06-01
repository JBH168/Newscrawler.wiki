# Database System

We use MySQL for the storage of meta information about the news article. The HTML file of the article itself is saved in a separate file system on the server/ computer where the crawler will reside. An attribute of the table is the absolute file path within the local filesystem of the form *(/crawler/<website>/<datetime>/<article.htlm / in process)*. 

The advantages with this solution include a smaller and more easily transferable database, direct access to the raw HTML files, and the option to compress files which are no longer needed. 

The MySQL database consists of two tables "CurrentVersion" and "ArchiveVersion". "CurrentVersion" is a duplicate of the table "ArchiveVersion". 
In the table "CurrentVersion" only the latest articles are saved. The other table consists of all old versions, respectively with the according meta-information. During a further crawling, the topically crawled articles are stored in the CurrentVersion-table. The relevant old version of the crawled article (after comparison of URL) - that is in the CurrentVersion-table until then - is shifted to the ArchiveVersion-table. With the attributes "ancestor" and "descendant" a connection between the different versions is created.
Subsequently all current versions of the news articles reside in the CurrentVersion-table - all old versions in the ArchiveVersion-table. Thus a direct access to all current versions without browsing a huge table with all articles is possible.  

## Meta information

The database consists of the following attributes and corresponding data types:


* `id : unsigned int`
* `localPath : varchar(255)`		*(link to HTML code in file system)*
* `modifiedDate : datetime`             *(upload or modification date of article)*
* `downloadDate : datetime`		*(datetime of storage in DB / file system)*
* `sourceDomain : varchar(255)`
* `url : varchar (2000)`
* `hashedName : varchar(32)`		*(for the file name)*
* `title : varchar(255)`                *(title of news article)*
* `version : unsigned smallint`         *(for the distinction of different downloads - you can directly see, how many versions of this article are downloaded before; direct access to a certain version)*
* `ancestor : unsigned int`		*(id of ancestor version)*
* `descendant : unsigned int`		*(id of descendant version)*

Below a preliminary sketch of the DB implementation (a single row of the CurrentVersion-table).

```
id: 1234
localPath: (in process; presumably: /2016/06/01/polizei-offene-haftbefehle-pol.0b4eda368d6c23058aa4f32c596867.html)
modifiedDate: 2016-06-01 10:40:00
downloadDate: 2016-06-01 12:55:00
sourceDomain: http://www.zeit.de/index
url: http://www.zeit.de/politik/deutschland/2016-05/polizei-offene-haftbefehle-politisch-motivierte-taten
hashedName: (in process)
title: 280 Tage auf der Flucht
version: 3
ancestor: 1215
descendant: null
```

