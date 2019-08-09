# Overview

Formatters are used to transform the input data to ``OutputHandlers``, before it's handled by such ``OutputHandler``.

They're specifically utilised within ``FormattingOutputHandlers``.

# Usage

One may define their own ``MatchFormatter`` by implementing the ``format`` method from the ``Formatter`` interface. Such method takes a ``Match`` as input, and returns an object, with a type of the generic type of the ``MatchFormatter``.

## Example

The following example is of a ``MatchFormatter`` that formats input ``Matches`` into ``Duration`` objects, where such ``Duration`` is the duration obtained from the input ``Match``:

```java
public class ExampleFormatter extends MatchFormatter<Duration> {
    public Duration format(Match m) {
        return m.getDuration();
    }
}
```

# Presets

Contained within ``presets/matchformatters`` one may find preset ``MatchFormatters``:

- ``DoNothingMatchFormatter`` - Simply passes through the input Match without any modification, i.e returns a Match which is the same as the input Match.
- ``TeamStatsMatchFormatter`` - Formats an input ``Match`` into a ``Teams`` object, which stores two Orianna core ``Team`` objects for both the red and blue team of the input ``Match``.
- ``EloMatchFormatter`` - Formats an input ``Match`` into a ``MatchEloData`` object, which stores the Orianna core ``Match`` object itself and an associated ``Rank`` with it. Such ``Rank`` is obtained from a ``MatchEloEstimator`` - find further information in the ``Estimators`` section of this wiki.
- ``StringMatchFormatter`` - Utilises an inner ``Formatter`` that formats ``Matches`` into any object, and then utilises Gson to serialise the obtained object into a ``String``.