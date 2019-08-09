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

