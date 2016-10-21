# I am a user!

Hey there.

First of all you should get the project running. Therefore read one of the following guides:

 * [Advanced but short](Setup - Basic)
 * [Not so advanced and detailed](Setup - Basic)

After you've done that, you can read more about the configuration, use cases etc. below.

## Table of contents

  * This site

    * [Advanced Settings](#markdown-header-advanced-settings)
    * [Use Cases](#markdown-header-use-cases)
    * [Where is my meta-data?](#markdown-header-where-is-my-meta-data)
    * [Developer?](#markdown-header-developer)

  * Other sites

    * [Home](Home)
    * [Basic setup](Setup - Basic)
    * [Detailed setup](Setup - Basic)
    * [Configuration](Configuration)
    * [Database system](Database System)
    * [IDE](IDE)
    * [Logging](Logging)
    * [Output](Output)
    * [Spiders](Spiders)
    * [Testing](Testing)
    * [Thinking process](Thinking Process)
    * [Troubleshooting](troubleshooting)
    * [Anti-crawling Issues](Anti-crawling Issues)

## Advanced Settings

Until now you were running on the default configuration of the newscrawler.
You should already receive decent results on crawling the pages.
For advanced settings, the following things are important for you:

 * [Configuration](Configuration): This contains how to configure the newscrawler.cfg **and** input_data.json
 * [Spiders](Spiders): For crawling, so called spiders are used. You can set for every site a spider-type. But you should know, what which spider does.

## Use Cases ##

The two most common use cases, starting an initial crawl and extend it with new articles, are explained [in this article](Use-cases).

## Where is my meta-data?

Your meta-data is saved in a MySQL-database, set in the config.
It is saved using the structure explained [here](Database System).
For accessing the data directly, you should use a MySQL-application like [dbeaver](http://dbeaver.jkiss.org/download/) using the same credentials as set in the newscrawler.cfg.

## [Developer?](I am a developer)

We encourage you to read the [developer](I am a developer) docs to learn more about how the crawler and internals work.
