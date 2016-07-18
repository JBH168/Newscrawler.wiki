# I am a user!

Hey there.

First of all you should get the project running. Therefore read one of the following guides:

 * [Advanced but short](basic_setup)
 * [Not so advanced and detailed](Setup)

Now, after you've done that, you should be able to get this thing running.

## Table of contents

  * This site

    * Advanced Settings
    * Where is my meta-data?

  * Other sites

    * [Home](Home)
    * [Basic setup](basic_setup)
    * [Detailed setup](Setup)
    * [Configuration](Configuration)
    * [Database system](database_system)
    * [IDE](ide)
    * [Logging](Logging)
    * [Output](Output)
    * [Spiders](Spiders)
    * [Testing](Testing)
    * [Thinking process](Thinking_process)
    * [Troubleshooting](troubleshooting)

## Advanced Settings

Until now you were running on the default configuration of the newscrawler.
You should already receive decent results on crawling the pages.
For advanced settings, the following things are important for you:

 * [Configuration](Configuration): This contains how to configure the newscrawler.cfg **and** input_data.json
 * [Spiders](Spiders): For crawling, so called spiders are used. You can set for every site a spider-type. But you should know, what which spider does.

## Where is my meta-data?

Your meta-data is saved in a MySQL-database, set in the config.
It is saved using the structure explained [here](database_system).
For accessing the data directly, you should use a MySQL-application like [dbeaver](http://dbeaver.jkiss.org/download/) using the same credentials as set in the newscrawler.cfg.

## [Developer?](developer)

[It seems that you are not a developer. But we still encourage you to read also the developer docs to learn more how the crawlers and internals work.](developer)
