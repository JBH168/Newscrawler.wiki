# Database System

We use MySQL for the storage of meta information about the news article. The HTML file of the article itself is saved in a separate file system on the server/ computer where the crawler will reside. An attribute of the table is the absolute file path within the local filesystem of the form *(/crawler/<website>/<datetime>/<article.htlm / in process)*. 

The advantages with this solution include a smaller and more easily transferable database, direct access to the raw HTML files, and the option to compress files which are no longer needed. 

The MySQL database consists of two tables "CurrentVersions" and "ArchiveVersions". "CurrentVersions" is a duplicate of the table "ArchiveVersions". 
In the table "CurrentVersions" only the latest articles are saved. The other table consists of all old versions, respectively with the according meta-information. During a further crawling, the topically crawled articles are stored in the CurrentVersions-table. The relevant old version of the crawled article (after comparison of URL) - that is in the CurrentVersions-table until then - is shifted to the ArchiveVersions-table. With the attributes "ancestor" and "descendant" a connection between the different versions is created.
Subsequently all current versions of the news articles reside in the CurrentVersions-table - all old versions in the ArchiveVersions-table. Thus a direct access to all current versions without browsing a huge table with all articles is possible.  

## Meta information

The database (each of the tables) consists of the following attributes and corresponding data types:


* `id : unsigned int`
* `local_path : varchar(255)`		*(link to HTML code in file system)*
* `modified_date : datetime`             *(upload or modification date of article)*
* `download_date : datetime`		*(datetime of storage in DB / file system)*
* `source_domain : varchar(255)`
* `url : varchar (2000)`
* `rss_title : varchar(255)`                *(RSS title of news article)*
* `html_title : varchar(255)`            *(HTML title of news article)'
* `version : unsigned smallint`         *(for the distinction of different downloads - you can directly see, how many versions of this article are downloaded before; direct access to a certain version)*
* `ancestor : unsigned int`		*(id of ancestor version)*
* `descendant : unsigned int`		*(id of descendant version)*

Below the Entity Relationship Diagram of the database.

![ERDiagram.png](https://bitbucket.org/repo/yk9LaG/images/2530413800-ERDiagram.png)




