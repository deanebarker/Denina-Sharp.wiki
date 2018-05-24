A filter is simply a C# method with a specific signature that is registered with the pipeline.

For example, this filter simply appends " is awesome" to whatever is passed to it:

```
public static string AppendIsAwesome(string input, PipelineCommand command, ExecutionLog log)
{
  return String.Concat(input, " is awesome");
}
```

The `input` parameter is the string passed to the filter. The filter can perform any logic, then return a string whcih represents the output to be passed to the next filter.

To register this filter with the pipeline individually pass the `MethodInfo` and desired category name:

```
Pipeline.AddMethod(this.GetType().GetMethod("AppendIsAwesome"), "Deane");
```

The method would now be available in Denina scripts as:

```
Deane.AppendIsAwesome
```

Filters are not normally registered one at a time. Rather, an entire type or even an entire assembly can be reflected to locate filters based on attributes applied to types.

For example, we could add our method to a type, and decorate both the method and type:

```
[Filters("Deane")]
public class DeaneFilters
{
  [Filter]
  public static string AppendIsAwesome(string input, PipelineCommand command, ExecutionLog log)
  {
    return String.Concat(input, " is awesome");
  }
}
```

Then we could register the entire type, which will be reflected and all methods with a `Filter` attribute will be added under the category specified in the `Filters` attribute that was applied to the type.

```
Pipeline.AddType(typeof(DeaneFilters));
```

Similarly, we could reflect an entire assembly finding all types with a `Filters` attribute and adding all subsequent methods with a `Filter` attribute:

```
Pipeline.AddAssembly(Assembly.LoadFile("[path to assembly]"));
```

Filters are loaded by a "last one wins" methodology. If a filter is added with the same fully-qualified name as an existing filter, the existing filter is overwritten.

A bare `Filter` attribute will load the command name as the underlying method name. However, the command name can be changed by passing the desired name into the attribute constructor:

```
Filter("TheExcitingCommandName")
public static string TheBoringMethodName(string input, PipelineCommand command, ExecutionLog log)
{
...
}
```

## Using the Pipeline Command

Inside our filter, we can access the provided `PipelineCommand` object. For example, this filter replaces all examples of one string with another:

```
public static string Replace(string input, PipelineCommand command, ExecutionLog log)
{
  var oldValue = command.GetArgument("old");
  var newValue = command.GetArgument("new", String.Empty);
  return input.Replace(oldValue, newValue);
}

// To use
Text.Replace -old:foo -new:bar
```

The `GetArgument` method takes the name of the argument and an optional default value if that argument is not found.

Arguments can be specified multiple times. `GetArgument` will return the first value. If you would like all values, use `GetMutiArgument` which will return a `List<string>`.

Technically, filters can be loaded more than once and be therefore available under two different commands. The filter could modify its function based on the actual command which was invoked:

```
[Filter("ReplaceWithFoo")]
[Filter("ReplaceWithBar")]
public static string ReplaceWithSomething(string input, PipelineCommand command, ExecutionLog log)
{
  return input.Replace(command.GetArgument("old"), command.Name == "ReplaceWithFoo" ? "foo" : "bar");
}
```

**Note:** This functionality is presently broken due to a documentation issue. See #1.

## Filter Dependencies

Filters can require one or more types to be available before being made available. If the types are not available, the filter will not load. This allows developers to write filters which require supporting libraries -- to use the filter, the required libraries must be installed in the runtime.

Dependencies are specified via the `Requires` attribute. For example:

```
[Filter]
[Requires("AngleSharp.Parser.Html.HtmlParser, AngleSharp", "AngleSharp is an open-source markup parsing library.")]
public static string MyFilter(string input, PipelineCommand command, ExecutionLog log)
{
...
}
```

When loading filters, the `Pipeline` will attempt to find `AngleSharp.Parser.Html.HtmlParser, AngleSharp` via `Type.GetType()`. If it is unable to locate this class, the filter will not load.

Filters that do not load have their names and a description of the missing dependency added to `hiddenCommandMethods` to allow for debugging.