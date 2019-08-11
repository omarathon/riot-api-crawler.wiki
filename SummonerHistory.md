# Overview

The ``SummonerHistory`` class manages the previously visited ``Summoners``. It utilises a cache, and memorises visited ``Summoners`` for by default *1 day*. We memorise the obtained ``MatchHistory`` for each visited ``Summoner``, such that when the ``Crawler`` is backtracking it does not have to re-obtain the ``MatchHistory``.

One may set their own remember duration, or completely set their own properties for its inner cache, by utilising its constructor and passing their own ``SummonerHistory`` to their ``CrawlerConfig`` which is where it is stored. Also, one may export their ``SummonerHistory`` object entirely and resume a crawl operation with their previous cache by configuring their ``CrawlerConfig`` with the old ``SummonerHistory`` from the previous run. One may also access its inner ``LoadingCache``, where its contents may be exported if one wishes to save the state of the previous crawl run between offline runs.

# Usage

When constructing a ``CrawlerConfig``, a default ``SummonerHistory`` is constructed and used within. However, one may construct their own ``SummonerHistory`` and pass it as the final parameter in a ``CrawlerConfig``, if they wish to use a custom ``SummonerHistory`` (they may also use the mutator method within ``CrawlerConfig``).

Please visit the ``Caching`` page of this Wiki to see information regarding configuring caches from ``CacheBuilders``.

## Examples

If one wishes to construct their own ``SummonerHistory`` with a different remember duration, this may be done as follows (here we set it to 6 hours):

```java
SummonerHistory summonerHistory = new SummonerHistory(6, TimeUnit.HOURS);
```

and indeed if one wishes to load a CrawlerConfig with such SummonerHistory (where matchFilter, summonerFilter and maxMatches are existing ``MatchFilter``, ``SummonerFilter`` and ``int`` parameters respectively):

```java
CrawlerConfig crawlerConfig = new CrawlerConfig(matchFilter, summonerFilter, maxMatches, summonerHistory);
```

If one wishes to set the inner cache of their ``SummonerHistory``, this may be done as follows:

```java
// construct your own Cache of Summoners and MatchHistories, and populate it...
Cache<Summoner, MatchHistory> cache = CacheBuilder.newBuilder().build();

Summoner exampleSummoner = Summoner.named("pff").withPlatform(Platform.EUROPE_WEST).get();
MatchHistory exampleMatchHistory = MatchHistory.forSummoner(exampleSummoner).get();

cache.put(exampleSummoner, exampleMatchHistory);
// continue populating... (can load from a Map<Summoner, MatchHistory> if it's large)
        
// now set the SummonerHistory's cache
summonerHistory.setCache(cache);
```





