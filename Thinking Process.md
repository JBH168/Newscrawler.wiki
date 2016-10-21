# Thinking Process

## Table of contents
[TOC]

## Introduction
This document aims to visualize the project's thinking process:
Why did we decide for or against one or another option?

## First decision: Crawling Framework
We decided to use scrapy as our crawling framework, because it fits the project's needs in terms of

* flexibility
* cross-platform-support
* documentation
* long-term-support

## Second decision: Heuristics for detection of articles
For the recent state and the background see:
[Heuristics](project_files/newscrawler_helper_classes_heuristics)

## Third decision: Output system

First there was the idea of Json Files for the storage of meta information and the HTML code of the news article. But this solution implicates many problems like the processing of meta information. Following the thought about implementing a database system (DBMS) instead. Below some collected advantages and disadvantages of using a DBMS are listed.

### Advantages of using DBMS
* easier to implement (using SQL)
* the handling of too long URLs is easier
* less data system problems like write permissions and folder strucutre
* easier creation of historie
* quick handling of querries
* easier resuming (latching is visible, e. g. by using auxiliary tables that show the already downloaded articles; on-the-fly entries of results)
* consistency (data structure: cannot easily delete something that is based on other data)
* easier processing of meta data

### Disadvantages of using DBMS
* not easy to export/ copy outputs
* difficult migration of data set
* performance problems e. g. by handling of many blobs

**After weighing up we decide us to use DBMS. In general, DBMS are not suitable for the storage of (huge) HTML files. We solve this problem by using a DBMS for the storage of meta-information and a separate file system for saving the HTML code (more about see "Implementation of DBMS - third point). An attribute of the database table contains a path description of the according HTML file on the server/ computer.**


## Implementation of DBMS

We had different ideas about the implementation of the DBMS: 1) Pure MySQL, 2) Lucene and 3) MySQL for the storage of meta information and File System for saving the HTML files. In the following the three solutions and the according (dis)advantages are described.


### 1) Pure MySQL

For this solution we would create two tables "Meta" and "Data". The Meta table would store all of the necessary information for the crawling and comparison processes. The Data table would store the raw HTML files, as well as a reference ID for easy access. 
The advantage of splitting the two tables, is that we would be able to bring more Meta table entries into main memory at a time,  without having to unnecessarily load the much larger HTML files for each query. The HTML files could then be extracted from the database at any time with a simple query. The main disadvantage with this storage solution, is that we would be required to use a large data type to store the HTML files, and thus would create a very large database.

### 2) Lucene

Lucene, as well as ElasticSearch, are great query engines for parsing through text data, and they also natively include text compression for space savings. Unfortunately, no one in the team has any experience with either of these options, so we would need to invest a fair amount of time learning how to manipulate and correctly administer either system. 
Additionally, our plans do not necessitate large amounts of text parsing once the HTML files have been added to the storage system. The current implementation parses all necessary meta-data prior to storage.

### 3) MySQL for the storage of meta information and File System for saving the HTML files

This storage solution would be a combination of MySQL and local file storage on the server/ computer where the crawler will reside.  
The advantages with this solution include a smaller and more easily transferable database, direct access to the raw HTML files, and the option to compress files which are no longer needed. Our familiarity with and the bountiful documentation for MySQL will accelerate current development, as well as future additions to the crawler. The primary disadvantage would be the lack of transaction control, such as with a database, when manually working with the HTML files.

There have been two ideas about implementing the third solution. First, we would implement a single table with all meta-information and all versions of articles. But in real, only the current version of the articles is interesting for a further processing of the articles (article-extraction). Thus, a direct access to all topical articles would be great! In the "one-table-for-all-information"-version you have to search the whole table with all articles (descendant == null) for this. That is costly. 
So, we had a further idea about implementing of the DB: The MySQL database consists of two tables "CurrentVersions" and "ArchiveVersions". "CurrentVersions" is a duplicate of the table "ArchiveVersions". In the table "CurrentVersions" only the latest articles are saved. The other table consists of all old versions, respectively with the according meta-information. During a further crawling, the topically crawled articles are stored in the CurrentVersions-table. The relevant old version of the crawled article (after comparison of URL) - that is in the CurrentVersions-table until then - is shifted to the ArchiveVersions-table. With the attributes "ancestor" and "descendant" a connection between the different versions is created. Subsequently all current versions of the news articles reside in the CurrentVersions-table - all old versions in the ArchiveVersions-table. Thus a direct access to all current versions without browsing a huge table with all articles is possible. This solution entails huge advantages for the further article ectraction: merely overlooking the CurrentVersions-table to hold all current versions of articles at one go!

**After weighing up we decide for the third solution with two tables "CurrentVersions" and "ArchiveVersions". This solution is especially useful for the longterm storage of huge HTML files and the processing of the HTML files of all current versions of articles.**

## Fourth decision: RSS-Crawler

We couldn't imagine that the existing News Crawlers (e. g. Google News) download all the news pages including all their subpages (that are articles) each and every time - it would take way too much time. So we wanted to find out whether they have a strategy to skip some pages.

By searching different documentations of existing News Crawlers (from Google News to smaller ones) for a solution we couldn't find any important information or mostly no documentation. So we made contact with the developer of selfoss (https://selfoss.aditu.de/) amongst others - an open source multipurpose rss reader, live stream, mashup and universal web aggregator. The developer's name is Tobias Zeising. He answered that selfoss is based on RSS feeds. Almost all (!) news pages offers a RSS feed in which all new articles are presented as XML. Selfoss loads a feed and checks whether a new entry was added. In this case the single article is added.

So, we decided to try this approach also... and it works :)

For more information about our RSS Crawler see [here](project_files/rss_crawler).
