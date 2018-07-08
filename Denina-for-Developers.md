## Initialization

To initialize Denina, do this one time in your code:

```
Pipeline.Init();
```

This is an explicit step to ensure that you can bind events prior to the pipeline loading the core commands (see [Managing Available Commands](#managing-available-commands) below for an example of events that will raise during the `Init` process.)

`Init` will clear _all_ commands, and reload the defaults, so call `Init` prior to loading any custom commands.

## Creating an Executing a Pipeline

To execute a pipeline, simply (1) create the `Pipeline` class with a set of commands, and (2) pass a string to the `Execute` method which will return the result

```c#
var pipeline = new Pipeline("Text.Append -suffix:Bond.");
var result = pipeline.Execute("My name is Bond. James ");
// result: "My name is Bond. James Bond."
```

When passed as a string, commands are delimited by a newline. They can be added individually as well:

```c#
var pipeline = new Pipeline();
pipeline.AddCommand("Text.Append -suffix:Bond.");
pipeline.AddCommand("Text.Append -suffix:\"Shaken, Not Stirred.\"");
```

The pipeline operates on a series of `PipelineCommand` objects. When passed as a string, commands are parsed by the `PipelineCommandParser` and converted to `PipelineCommand` objects.

If desired, `PipelineCommand` objects can be created manually, rather than parsed from a string:

```c#
var command = new PipelineCommand();
command.CommandName = "Text.Append";
command.CommandArgs.Add("suffix", "Bond.");
	
var pipeline = new Pipeline();
pipeline.AddCommand(command);
```

## Variables

Variables can be pre-set, either globally or for a specific pipeline.

This variable would be available in _all_ pipelines.

```c#
Pipeline.SetGlobalVariable("name", "James Bond");
```

This variable would only be available in executions of _this_ particular pipeline.

```c#
var pipeline = new Pipeline();
pipeline.SetVariable("name", "James Bond")
````

## Events

The `PipelineComplete` event is static and runs whenever _any_ pipeline has completed executing but before it returns its output. You can modify what it returns.

```c#
Pipeline.PipelineComplete += (s,e) => {
  if(e.Value.Contains("James Bond"))
  {
    e.Value = e.Value + " God save the Queen.";
  }
};

var pipeline = new Pipeline("Text.Append -suffix:Bond.");
var result = pipeline.Execute("My name is Bond. James ");
// result: "My name is Bond. James Bond. God save the Queen."
```

This example would add static output to the result of every single pipeline execution.

The `PipelineCreated` event is static and runs when a new pipeline is created. (It runs only a single time, on pipeline created. It does _not_ run before each execution of that pipeline.)

This example would pre-set a variable to the username of the current user.

```c#
Pipeline.PipelineCreated += (s, e) =>
{
  e.Pipeline.SetVariable("username", Membership.GetUser().UserName);
};
```

Filter execution of bookended by two events:

```
pipeline.OnFilterExecuting
pipeline.OnFilterExecuted
```

Note that these are _instance_ events, not static events. So, you bind your handlers to a specific pipeline, and these events raise whenever that pipeline executes. Both events get a `FilterEventArgs` object, which has properties for:

* `Command`: The command object which invoked the filter
* `Input`: The string value being sent into the filter. This is only populated in `OnFilterExecuting` and is null otherwise
* `Output`: The string value coming out of the filter. This is only populated in `OnFilterExecuted` and is null otherwise

In `OnFilteredExecuting` you can change the input text and even the command -- the filter will execute on the input text and command objects that your event handler modifies. In `OnFilterExecuted` you can change the output text, which is the value that will be passed to the new filter.

## Managing Available Commands

All available commands can be found under the `Pipeline.CommandMethods` collection.

To add new filters and commands, see [[Writing Filters]].

Commands can be removed from the pipeline if any default commands are undesirable. This can be done individually, or by entire category:

```c#
Pipeline.RemoveCommand("Sql.GetXml");
Pipeline.RemoveCommandCategory("Sql");
```

Also, the `CommandLoading` event can be used to cancel the loading of a command, by setting the `e.Cancel` boolean:

```c#
Pipeline.CommandLoading += (s,e) =>
{
  if(e.FullyQualifiedCommandName.ToLower() == "text.append" && iAmInABadMood)
  {
    e.Cancel = true;
  }
}
```

That event is raised for each command before it is loaded. If you'd rather simply modify the command before it's loaded, the name can be changed by modifiying the `e.FullyQualifiedCommandName` property, and the underlying filter method can even be swapped by modifiying the the `e.Method` property.

(Remember that the default commands are loaded during the `Pipeline.Init` method, so this event must be bound _prior_ to that being invoked.)