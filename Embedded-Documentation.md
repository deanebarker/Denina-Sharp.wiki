Denina filters should have embedded documentation, via attributes. The intention is be able to provide in-context help to editors because all documentation will be loaded along with the available filters.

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
The `Filter` attribute provides the `Name` and `Description` of the filter.

The `ArgumentMeta` attribute provides information about required and optional arguments. The constructor takes a `Name` value, a `Required` boolean, and a `Description`. This attribute is repeatable.

The `CodeSample` attribute provides a sample of use. The constructor takes an example of `Input`, a sample `Command` string, and what the resulting `Output` would be. This attribute is repeatable.

## Resource Files

If text for any value is too long to be comfortably written in the attribute, it can be loaded from an embedded text file. Any documentation value that begins with `resource:` followed by a value, will have its value loaded from an embedded resource file at:

`DocResources / [CategoryName] / [FilterName] [ResourceValue]`

For the filter example above, the input of the code sample would be loaded from:

`DocResources/Html/Extract/html-extract-input.html`

## Accessing Documentation

Two static properties contain all the embedded documentation for all loaded filters:

```c#
Pipeline.CategoryDoc
Pipeline.FilterDoc
```

Each is a dictionary, keyed by the name of the category, or the fully-qualified name of the filter (category name, dot, filter name).

For example, to provide your editors with a list of all available filters and their arguments:

```c#
foreach(var filterDoc in Pipeline.FilterDoc.Values)
{
  Console.WriteLine($"Name: {filterDoc.Name}");
  Console.WriteLine($"Description: {filterDoc.Description}");
  Console.WriteLine("Arguments:");
  foreach(var argumentMeta in filterDoc.Arguments)
  {
    Console.WriteLine($"{argumentMeta.Name} ({argumentMeta.Required}): {argumentMeta.Description}");
  }
  Console.WriteLine(string.Empty);
}
```