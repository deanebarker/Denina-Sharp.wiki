Denina filters should have embedded documentation, via attributes. The intention is to be able to provide in-context help to editors because all documentation will be loaded along with the available filters.

The filter documentation in this wiki is generated automatically from this embedded documentation.

Here is an example of a filter with documentation attributes:

```c#
[Filter("Extract", "Extracts an element from an HTML string.")]
[ArgumentMeta("path", true, "The AngleSharp selector (very CSS like).")]
[CodeSample("resource:html-extract-input.html", "Html.Extract -path:div#a", "James Bond")]
public static string Extract(string input, PipelineCommand command, ExecutionLog log)
{
...
}
```
The `Filter` attribute provides the `Name` and `Description` of the resulting command. (Why not a `Command` attribute? Because the attribute is declaring "this is a filter," and the parameters are documenting the command which invokes it. And yes, it's a finely-grained distinction.)

The `ArgumentMeta` attribute provides information about required and optional arguments. The constructor takes a `Name` value, a `Required` boolean, and a `Description`. This attribute is repeatable.

The `CodeSample` attribute provides a sample of use. The constructor takes an example of `Input`, a sample `Command` string, and what the resulting `Output` would be. This attribute is repeatable.

## Resource Files

If the text for any value is too long to be comfortably written in the attribute, it can be loaded from an embedded text file. Any documentation value that begins with `resource:` followed by a value, will have its value loaded from an embedded resource file at:

`DocResources / [CategoryName] / [FilterName] [ResourceValue]`

For the command example above, the input of the code sample would be loaded from:

`DocResources/Html/Extract/html-extract-input.html`

## Accessing Documentation

Two static properties contain all the embedded documentation for all loaded commands:

```c#
Pipeline.CategoryDocs
Pipeline.CommandDocs
```

Each is a dictionary, keyed by the name of the category, or the fully-qualified name of the command (category name, dot, command name).

For example, to provide your editors with a list of all available commands and their arguments:

```c#
foreach(var commandDoc in Pipeline.CommandDocs.Values)
{
  Console.WriteLine($"Name: {commandDoc .Name}");
  Console.WriteLine($"Description: {commandDoc .Description}");
  Console.WriteLine("Arguments:");
  foreach(var argumentMeta in commandDoc .Arguments)
  {
    Console.WriteLine($"{argumentMeta.Name} ({argumentMeta.Required}): {argumentMeta.Description}");
  }
  Console.WriteLine(string.Empty);
}
```

## Documentation Loading Events

If you would like to modify the documentation for _your_ specific installation of Denina, you can attach to two static events:

```
Pipeline.OnCommandDocLoading
Pipeline.OnCategoryDocLoading
```

(These events must be attached before `Pipeline.Init()` is called, as all documentation is loading during initialization.)

Both of these provide the `CommandDoc` or `CategoryDoc` that is being loaded and give you the opportunity to modify it. On the `DocumentationEventArgs` there are properties for both -- one will be populated, and one will be `null`, depending on which event is being raised.

You could use these events, for example, to intercept the loading of any command in the `Sql` category and append the names of valid connection strings in your environment:

``` c#
Pipeline.OnCommandDocLoading += (s,e) =>
{
   if(e.CommandDoc.Name.ToLower().StartsWith("sql."))
   { 
      e.CommandDoc.Description = String.Concat(
        e.CommandDoc.Description,
        Environment.NewLine,
        Environment.NewLine,
        "Available connection strings: foo, bar, baz"
       );
    }
}
```