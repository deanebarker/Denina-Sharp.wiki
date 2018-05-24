A filter is simply a C# method with a specific signature that is registered with the pipeline.

For example, this filter appends " is awesome" to whatever is passed to it:

```
public static string AppendIsAwesome(string input, PipelineCommand command, ExecutionLog log)
{
  return String.Concat(input, " is awesome");
}
```

The `input` parameter is the string passed to the filter. The filter can perform any logic, then return a string which is the output to be passed to the next filter.

To register this filter with the pipeline individually, pass a `MethodInfo` object representing the filter method and the desired category name:

```
Pipeline.AddMethod(this.GetType().GetMethod("AppendIsAwesome"), "MyFilters");
```

The method would now be available in Denina scripts as:

```
MyFilters.AppendIsAwesome
```

Filters are not normally registered one at a time. Rather, a  type or even an entire assembly can be reflected to locate filters based on attributes.

For example, we could add our method to a type, and decorate both the method and type:

```
[Filters("MyFilters")]
public class MyFilters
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
Pipeline.AddType(typeof(MyFilters));
```

Similarly, we could reflect an entire assembly finding all types with a `Filters` attribute and adding all contained methods with a `Filter` attribute:

```
Pipeline.AddAssembly(Assembly.LoadFile("[path to assembly]"));
```

Filters are loaded by a "last one wins" rule. If a filter is added with the same fully-qualified name as an existing filter, the existing filter is overwritten. This means that an implementation could replace the core filters, if desired.

A bare `Filter` attribute will load the method mapped to a command of the same name. However, the command name can be changed by passing the desired name into the attribute constructor:

```
Filter("TheExcitingCommandName")
public static string TheBoringMethodName(string input, PipelineCommand command, ExecutionLog log)
{
...
}
```

Assuming it was registered under a category of `MyFilters`, this method would be found under `MyFilters.TheExcitingCommandName`.

## Using the Pipeline Command

Inside our filter method, we can access the provided `PipelineCommand` object. For example, this filter replaces all examples of one string with another:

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

Attempts to access a non-existent argument will throw an exception, so the command object exposes a `HasArgument` method to test for argument existence. Additionally, a raw collection of all arguments is provided under `CommandArguments`.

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

**Note:** This functionality is presently broken due to a documentation issue. See #3.

## Filter Dependencies

Filters can require one or more types to be available before being load during static `Pipeline` initialization. If the types are not available, the filter will not load. This allows developers to write filters which require supporting libraries -- to use the filter, the required libraries must be installed in the runtime.

Dependencies are specified via the `Requires` attribute. For example:

```
[Filter]
[Requires("AngleSharp.Parser.Html.HtmlParser, AngleSharp", "AngleSharp is an open-source markup parsing library.")]
public static string MyFilter(string input, PipelineCommand command, ExecutionLog log)
{
...
}
```

When attempting to load this filter, the `Pipeline` will try to find `AngleSharp.Parser.Html.HtmlParser, AngleSharp` via `Type.GetType()`. If it is unable to locate this type, the filter will not load.

Filters that do not load have their names and a description of the missing dependency added to the `hiddenCommandMethods` collection. If a command is called which has not been loaded, this collection is checked, and if the missing command is found here, the missing dependency message is sent back in the exception. 