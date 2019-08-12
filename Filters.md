# Overview

Filters are essential to controlling the movement of the crawler through Matches and Summoners, as well as in restricting the data sent to an [OutputHandler](../blob/master/riotapicrawler/src/lib/handler/OutputHandler.java).

There are two main filters:
- [SummonerFilter](../blob/master/riotapicrawler/src/lib/filter/SummonerFilter.java) - Filters a [Summoner](https://github.com/meraki-analytics/orianna/blob/master/orianna/src/main/java/com/merakianalytics/orianna/types/core/summoner/Summoner.java).
- [MatchFilter](../blob/master/riotapicrawler/src/lib/filter/MatchFilter.java) - Filters a [Match](https://github.com/meraki-analytics/orianna/blob/master/orianna/src/main/java/com/merakianalytics/orianna/types/core/match/Match.java).

Both SummonerFilters and MatchFilters are [GhostFilters](../blob/master/riotapicrawler/src/lib/filter/GhostFilter.java). A GhostFilter is a [MemorisingFilter](../blob/master/riotapicrawler/src/lib/filter/MemorisingFilter.java), which overrides the MemorisingFilter's ``apply`` method to firstly check whether the incoming GhostObject exists. If not, it's instantly rejected by the filter, otherwise the filter proceeds to be applied.

# Usage

One may define their own [Filter](../blob/master/riotapicrawler/src/lib/filter/Filter.java) by implementing its ``filter`` method, predicating the input object of the filter's type.

Since SummonerFilter and MatchFilter both **only** have their ``filter`` method unimplemented, it's the only method one must implement to obtain a fully functioning filter.

## Examples

Below is an example for constructing your own SummonerFilter:

```java
public class ExampleFilter extends SummonerFilter {
    public boolean filter(Summoner s) {
        // predicate the input Summoner here
    }
}
```

and similarly constructing your own MatchFilter:

```java
public class ExampleFilter extends MatchFilter {
    public boolean filter(Match m) {
        // predicate the input Match here
    }
}
```

# Presets

Contained within [presets/summonerfilters](../blob/master/riotapicrawler/presets/summonerfilters) and [presets/matchfilters](../blob/master/riotapicrawler/presets/matchfilters), one may find preset SummonerFilters and MatchFilters.

## Preset SummonerFilters
- [AllowAllSummonerFilter](../blob/master/riotapicrawler/presets/summonerfilters/AllowAllSummonerFilter.java) - simply returns true in the predicate for the SummonerFilter - accepts any input Summoner.
- [LevelSummonerFilter](../blob/master/riotapicrawler/presets/summonerfilters/LevelSummonerFilter.java) - accepts all Summoners that are level 30 and above, and rejects all Summoners below level 30.
- [EloSummonerFilter](../blob/master/riotapicrawler/presets/summonerfilters/EloSummonerFilter.java) - predicates Summoners based upon whether their [Rank](../blob/master/riotapicrawler/presets/util/Rank.java) obtained from a [SummonerEloEstimator](../blob/master/riotapicrawler/presets/util/estimators/lib/SummonerEloEstimator) belongs to a [Set](https://docs.oracle.com/javase/7/docs/api/java/util/Set.html) of input "allowed" Ranks. If it does, the Summoner is accepted by the filter, otherwise it's rejected. Refer to [[Estimators Wiki Page|Estimators]] for more information on SummonerEloEstimators.

## Preset MatchFilters
- [AllowAllMatchFilter](../blob/master/riotapicrawler/presets/matchfilters/AllowAllMatchFilter.java) - simply returns true in the predicate for the MatchFilter - accepts any input Match.
- [GameDurationMatchFilter](../blob/master/riotapicrawler/presets/matchfilters/GameDurationMatchFilter.java) - accepts all Matches that are 20 mins or longer, and rejects any Match that has a duration less than 20 mins.
- [QueueMatchFilter](../blob/master/riotapicrawler/presets/matchfilters/QueueMatchFilter.java) - accepts only Matches that are of one of the accepted [Queues](https://github.com/meraki-analytics/orianna/blob/master/orianna/src/main/java/com/merakianalytics/orianna/types/common/Queue.java), with a given Set of allowed Queue objects for ``match.getQueue()`` to match with.
- [EloMatchFilter](../blob/master/riotapicrawler/presets/matchfilters/EloMatchFilter.java) - Obtains the Rank of a Match based upon a given [MatchEloEstimator](../blob/master/riotapicrawler/presets/util/estimators/lib/MatchEloEstimator) (see the [[Estimators Section of the Wiki|Estimators]]). Then, only accepts Matches that are of an accepted Rank, where the accepted Ranks are given as a Set of Rank objects.






