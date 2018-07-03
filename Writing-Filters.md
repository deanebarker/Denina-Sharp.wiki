A filter is simply a C# method with a specific signature that is registered with the pipeline. (Remember: a _command_ is the text string that invokes the filter -- the difference is subtle, but important; see [[Definitions]].)

For example, this filter appends " is awesome" to whatever is passed to it:

```c#
public static string AppendIsAwesome(string input, PipelineCommand command, ExecutionLog log)
{
  return String.Concat(input, " is awesome");
}
```

The `input` parameter is the string passed to the filter. The filter can perform any logic, then return a string which is the output to be passed to the next filter.

A core tenet of Denina is that _the only thing passed between filters are strings_. If you have an object, you will need to serialize that to a string format that the next filter understands and can work with.

Two other objects are passed into your filter:

* The `PipelineCommand` object that was used to invoke the filter. See [Using the Pipeline Command](#using-the-pipeline-command) below.
* An `ExecutionLog` object that is monitoring the execution of this filter. You can add diagnostic, reporting, or debug messages to this object if desired. See [[Debug Data]].

Usage of those objects is optional. If your filter does not need to perform any action, it should simply pass the `input` through, unchanged.

```c#
public static string DoAbsolutelyNothing(string input, PipelineCommand command, ExecutionLog log)
{
  return input;
}
```

## Registering Filters

To register the example filter above with the pipeline individually, pass a `FilterDelegate` object representing the filter method, the desired category name, the desired command name, and an optional description:

```c#
Pipeline.AddCommand(AppendIsAwesome, "MyFilters", "AppendIsAwesome", "A description...");
```

The method would now be available in Denina scripts under this command:

```
MyFilters.AppendIsAwesome
```

Optionally, the method can be reflected:

```c#
Pipeline.ReflectMethod(AppendIsAwesome);
```

In this case, the category name is the name of the declaring type, and the command name is the name of the method itself.

Filters are not normally registered one at a time. Rather, a type or even an entire assembly is reflected to locate filters based on attributes.

For example, we could add our method to a type, and decorate the method with a `Filter` attribute:

```c#
public class MyFilters
{
  [Filter]
  public static string AppendIsAwesome(string input, PipelineCommand command, ExecutionLog log)
  {
    return String.Concat(input, " is awesome");
  }
}
```

Then we could register the entire type, which will be reflected and all methods with a `Filter` attribute will be added as commands.

```c#
Pipeline.ReflectType(typeof(MyFilters));
```

Clearly, this only makes sense when the type has more than one filter.

Similarly, we could add a `Filters` attributes to desired types, and reflect an entire assembly finding all types with a `Filters` attribute and adding commands for all contained methods with a `Filter` attribute:

```c#
[Filters]
public class MyFilters
{
  [Filter]
  public static string MyFilter(string input, PipelineCommand command, ExecutionLog log)
  {
    ...
  }
}

// Somewhere else in the code...
Pipeline.ReflectAssembly(Assembly.LoadFile("[path to assembly]"));
```

With both the `Filters` and `Filter` attributes, we can pass the desired category or command name into the constructor rather than just accept the type or method name:

```c#
[Filters("TheDesiredCategoryName")]
public class MyFilters
{
  [Filter("TheDesiredFilterName", "An optional description...")]
  public static string MyFilter(string input, PipelineCommand command, ExecutionLog log)
  {
    ...
  }
}
```

The only valid characters in command names are letters and numbers. If you attempt to add or reflect a filter with anything other than letters or numbers in the name of the command or category, they will be cleaned of these characters before loading.

Commands are loaded by a "last one wins" rule. If a command is added with the same fully-qualified name as an existing command, the existing command is overwritten. This means that an implementation could intentionally replace the core commands if desired.

## Using the Pipeline Command

Inside our filter method, we can access the provided `PipelineCommand` object. For example, this filter replaces all examples of one string with another:

```c#
public static string Replace(string input, PipelineCommand command, ExecutionLog log)
{
  var oldValue = command.GetArgument("old");
  var newValue = command.GetArgument("new", String.Empty);
  return input.Replace(oldValue, newValue);
}
```

To use this:

```
Text.Replace -old:foo -new:bar
```

The `GetArgument` method takes the name of the argument and an optional default value if that argument is not found.

Attempts to access a non-existent argument will throw an exception, so the command object exposes a `HasArgument` method to test for argument existence. Additionally, a raw collection of all arguments is provided under `CommandArguments`.

Arguments can be specified multiple times. `GetArgument` will return the first value. If you would like all values, use `GetMutiArgument` which will return a `List<string>`.

This filter removes multiple text strings specified by a repeated argument:

```c#
public static string RemoveText(string input, PipelineCommand command, ExecutionLog log)
{
  command.GetMultiArgument("text").ForEach(s =>
  {
    input = input.Replace(s, String.Empty);
  });
  return input;
}
```

It might be invoked like this:

```
MyFilters.RemoveText -text:foo -text:bar -text:baz
```

## Overloading Command Names

Filters can be mapped to more than one command name. The filter could modify its function based on the specific command which was used to invoke it:

```c#
[Filter("ReplaceWithFoo")]
[Filter("ReplaceWithBar")]
public static string ReplaceWithSomething(string input, PipelineCommand command, ExecutionLog log)
{
  var oldValue = command.GetArgument("old");
  var newValue = command.CommandName == "ReplaceWithFoo" ? "foo" : "bar";
  return input.Replace(oldValue, newValue);
}
```

Admit it, you were wondering why "filter" and "command" were conceptually and semantically differentiated. Well, here you go -- it's usually one-to-one, but it can be one-to-many. One _filter_ can be invoked by a theoretically infinite number of _commands_.

## Filter Dependencies

Filters can require one or more types to be available before being load during static `Pipeline` initialization. If the types are not available, the filter will not load. This allows developers to write filters which require supporting libraries -- to use the filter, the required libraries must be installed in the runtime.

Dependencies are specified via the `Requires` attribute. For example:

```c#
[Filter]
[Requires("AngleSharp.Parser.Html.HtmlParser, AngleSharp", "AngleSharp is an open-source markup parsing library.")]
public static string MyFilter(string input, PipelineCommand command, ExecutionLog log)
{
...
}
```

When attempting to load this filter, the `Pipeline` will try to find `AngleSharp.Parser.Html.HtmlParser, AngleSharp` via `Type.GetType()`. If it is unable to locate this type, the filter will not load.

Filters that do not load have their names and a description of the missing dependency added to the `hiddenCommandMethods` collection. If a command is called which has not been loaded, this collection is checked, and if the missing command is found here, the missing dependency message is sent back in the exception.

## Anonymous Methods as Filters

If you'd like to test a filter or have no need to make it reusable (so, no need for it to be "reflect-able" from an assembly), you can use an anonymous method:

```c#
Func<string, PipelineCommand, ExecutionLog, string> reverseTextFilter = (input, command, log) =>
{
  var characters = input.ToCharArray();
  Array.Reverse(characters);
  return new String(characters);
};

Pipeline.AddMethod(reverseTextFilter.Method, "Text", "Reverse");
```

If you want a cleaner syntax, the method signature is defined in `Pipeline.FilterDelegate`:

```c#
Pipeline.FilterDelegate reverseTextFilter = (input, command, log) =>
{
  [...]
}
```