# CColon-Webcrawler

Hey there! Who are you?

| [I am a developer *(I want to edit the source)*](I am a developer) | [I am a user *(I want to get the tool running)*](I am a user)  |
|:-:|:-:|
|   |   |

## About the project

CColon Webcrawler is a software developed by the CColon-team in the context of the lecture "Softwareprojekt" by the University of Konstanz in the summer term 2016.

Its goal is to download news-articles (and only news-articles) of multiple sites.

It relies heavily under [Scrapy 1.1](http://doc.scrapy.org/en/1.1/).

## Python Version

This program was originaly written in Python 2.7 and is tested there.
We decided to write it in Python 2.7 because Scrapy was only stable with this version.
Right now Scrapy is in a Python 3-beta. This program can run with Python 2.7 or Python 3.5 but is **only tested with Python 2.7**.

The main problem with Python 3 is the new string handling. Strings can be byte strings and normal strings.

[TypeError Troubleshooting](Troubleshooting)
