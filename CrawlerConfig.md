# Overview

A ``CrawlerConfig`` contains the tools used by the ``Crawler`` that determine its movement through ``Matches`` and ``Summoners``. 

The ``Crawler`` only considers ``Matches`` "crawlable" if the ``MatchFilter`` contained within the ``CrawlerConfig`` allows the ``Match``. Similarly, it only considers ``Summoners`` "crawlable" if its ``SummonerFilter`` allows the ``Summoner``.

Another consideration made by the ``Crawler`` is whether the ``Summoner`` has been crawled already (we do not want to repeat on the same ``Summoners``, since their ``MatchHistory`` has already been sent to the ``OutputHandler``!). Therefore, a ``CrawlerConfig`` also stores a ``SummonerHistory``, which keeps track of these already crawled ``Summoners``, with their corresponding ``MatchHistories``.

# Usage

One simply constructs a ``CrawlerConfig`` by passing it its ``MatchFilter``, ``SummonerFilter`` and ``maxMatches`` parameter, which is the number of ``Matches`` to obtain from each crawled upon ``Summoner's`` ``MatchHistory``. This parameter manages the scope to seek the next crawlable ``Summoner``, and also manages the number of ``Matches`` sent to the ``OutputHandler`` for each ``Summoner`` being crawled.

One may additionally pass their own ``SummonerHistory`` as a parameter to the constructor, which is detailed in the ``SummonerHistory`` page of this Wiki.

## Example

Given an already existing ``MatchFilter`` and ``SummonerFilter``, which are in the variables ``matchFilter`` and ``summonerFilter`` respectively, one may construct a ``CrawlerConfig`` that obtains 5 Matches from each crawling ``Summoner`` like so:

```java
CrawlerConfig crawlerConfig = new CrawlerConfig(matchFilter, summonerFilter, 5);
```

# Presets

There exist two preset ``CrawlerConfigs`` within the ``presets/crawlerconfigs`` folder:

- ``BasicCrawlerConfig``: a ``CrawlerConfig`` which uses an ``AllowAllMatchFilter``, an ``AllAllSummonerFilter`` and a given number of matches to obtain from each ``MatchHistory``. This ``CrawlerConfig`` crawls all ``Matches`` and ``Summoners``, and passes the given number of ``Matches`` to the ``OutputHandler`` for each ``Summoner``.
- ``AdvancedCrawlerConfig``: a ``CrawlerConfig`` which uses a ``GameDurationMatchFilter`` and a ``LevelSummonerFilter`` to only crawl ``Matches`` that are 20 minutes or longer, and ``Summoners`` that are level 30+. Uses a given ``maxMatches`` parameter, like the ``BasicCrawlerConfig``.