# Overview

A ``CrawlerConfig`` contains the tools used by the ``Crawler`` that determine its movement through ``Matches`` and ``Summoners``. 

The ``Crawler`` only considers ``Matches`` "crawlable" if the ``MatchFilter`` contained within the ``CrawlerConfig`` allows the ``Match``. Similarly, it only considers ``Summoners`` "crawlable" if its ``SummonerFilter`` allows the ``Summoner``.

Another consideration made by the ``Crawler`` is whether the ``Summoner`` has been crawled already (we do not want to repeat on the same ``Summoners``, since their ``MatchHistory`` has already been sent to the ``OutputHandler``!). Therefore, a ``CrawlerConfig`` also stores a ``SummonerHistory``, which keeps track of these already crawled ``Summoners``, with their corresponding ``MatchHistories``.