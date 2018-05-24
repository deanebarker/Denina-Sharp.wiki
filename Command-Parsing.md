Presently, command parsing is isolated to `PipelineCommandParser`, which is a static class providing one static method:

```
public static IEnumerable<PipelineCommand> ParseCommandString(string commandString)
{
...
}
```

There is _no_ parsing outside this class. Any string passed to this method is converted to a series of `PipelineCommand` objects and returned. As a best practice, _no parsing should happen outside of this method_.

TODO: Allow a "swappable" command parser, which allows implementations to write their own, or extend this one, allowing for command string modification prior to parsing, or `PipelineCommand` modification after parsing.