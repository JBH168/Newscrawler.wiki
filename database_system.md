# Database System

We use MySQL for the storage of meta information about the news article. The HTML file of the article itself is saved in a separate file system on the server/ computer where the crawler will reside. 

The MySQL database consists of *(Number of tables / in process)*, which is used to quickly process the potentially thousands of article entries. An attribute of the table is the absolute file path within the local filesystem of the form *(/crawler/<website>/<datetime>/<article.htlm / in process)*. 

The advantages with this solution include a smaller and more easily transferable database, direct access to the raw HTML files, and the option to compress files which are no longer needed. 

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
* `version : unsigned smallint`         *(for the distinction of different downloads)*
* `ancestor : unsigned int`		*(id of ancestor version)*
* `descendant : unsigned int`		*(id of descendant version)*


