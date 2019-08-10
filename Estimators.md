# Overview

``Estimators`` are used as an additional utility for the ``presets``. Specifically, currently implemented are ``SummonerEloEstimators`` and ``MatchEloEstimators``, which shall produce a ``Rank`` estimate from an input ``Summoner`` or ``Match`` respectively. Generally, an ``Estimator`` shall produce an estimate object with type E from an input object of type T. Then, additional support for caching results is implemented using such ``estimate`` method, and an estimate may be obtained from a ``MemorisingEstimator`` by utilising its ``getEstimate`` method.

# Usage

To construct a ``MemorisingEstimator``, one must implement its abstract ``estimate`` method as described above. For example, if one requires a ``MemorisingEstimator`` that produces ``Rank`` estimates from input ``Summoners``:

```java
public class ExampleEstimator extends MemorisingEstimator<Summoner, Rank> {
    public Rank estimate(Summoner summoner) {
        // make the estimate and return it...
    }
}
```

and indeed, this may be abstracted by utilising the given ``SummonerEloEstimator``, which is simply a ``MemorisingEstimator`` which takes a ``Summoner`` and produces a resulting rank:

```java
public class ExampleEstimator extends SummonerEloEstimator {
    public Rank estimate(Summoner summoner) {
        // make the estimate and return it...
    }
}
```

Similarly, there exists a ``MatchEloEstimator``, which produces ``Rank`` estimates from input ``Matches``.

# Presets

One may find two preset ``MemorisingEstimators`` in ``presets/util/estimators``:

- ``MaxSummonerEloEstimator`` - is a ``SummonerEloEstimator`` that produces the Summoner's maximum rank across a ``Set`` of input ``Queues`` (e.g if this set contained ranked solo 5v5 and ranked flex, it would return the Summoner's maximum rank across solo and flex, or null if no rank on either). Essentially, the ``MaxSummonerEloEstimator`` serves as a simple estimation of the elo of a ``Summoner`` (but do implement your own if you have a better determination).

- ``CommonMaxMatchEloEstimator`` - is a ``MatchEloEstimator`` that produces the Match's "common-max" rank. It utilises an input ``SummonerEloEstimator`` to obtain estimates for the ``Rank`` of each ``Participant`` in the ``Match``. Then, it passes this ``Set`` of ``Ranks`` to a ``CommonMaxRankCombiner``, which shall combine the ``Set`` of ``Ranks`` into a singular ``Rank``, which is the "common-max" across all of the input ``Ranks``. This combiner will firstly obtain the most common ``Tier`` out of all of the ``Ranks``, i.e the ``Tier`` that appears the most. If multiple ``Tiers`` appeared equally, the maximum of them is chosen as the "common tier". Now, across this "common tier", we seek the maximum ``Division`` out of all of the ``Ranks`` in that ``Tier`` from the ``Set``, and return the corresponding ``Tier``, ``Division`` pair, where the ``Tier`` is the "common tier" and the ``Division`` is the maximum division across all ``Ranks`` in the common tier. Essentially, the ``CommonMaxMatchEloEstimator`` serves as a simple estimation of the elo of a ``Match`` (but do implement your own if you have a better determination).


