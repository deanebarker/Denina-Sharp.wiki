To execute a pipeline, simply (1) create the `Pipeline` class with a set of commands, and (2) pass a string to the `Execute` method which will return the result

    var pipeline = new Pipeline("Text.Append -suffix:Bond.");
    var result = pipeline.Execute("My name is Bond. James ");
    // result: "My name is Bond. James Bond."

When passed as a string, commands are delimited by a newline. They can be added individually as well:

    var pipeline = new Pipeline();
    pipeline.AddCommand("Text.Append -suffix:Bond.");
    pipeline.AddCommand("Text.Append -suffix:\"Shaken, Not Stirred.\"");

The pipeline operates on a series of `PipelineCommand` objects. When passed as a string, commands are parsed by the `PipelineCommandParser` and converted to `PipelineCommand` objects.

If desired, `PipelineCommand` objects can be created manually, rather than parsed from a string:

    var command = new PipelineCommand();
    command.CommandName = "Text.Append";
    command.CommandArgs.Add("suffix", "Bond.");
	
    var pipeline = new Pipeline();
    pipeline.AddCommand(command);

## Variables

Variables can be pre-set, either globally or for a specific pipeline.

That variable would be available in _all_ pipelines.

    Pipeline.SetGlobalVariable("name", "James Bond");

This variable would only be available in executions of _this_ particular pipeline.

    var pipeline = new Pipeline();
    pipeline.SetVariable("name", "James Bond")

## Events

The `PipelineComplete` event is static and runs whenever _any_ pipeline has completed executing, before it returns its output. You can modify what it returns before final output.

    Pipeline.PipelineComplete += (s,e) => {
      e.Value = e.Value + " God save the Queen.";
    };

    var pipeline = new Pipeline("Text.Append -suffix:Bond.");
    var result = pipeline.Execute("My name is Bond. James ");
    // result: "My name is Bond. James Bond. God save the Queen."

This example would add static output to the result of every single pipeline execution.

The `PipelineCreated` event is static, and runs when a new pipeline is created. (It runs only a single time, on pipeline created. It does _not_ run before each execution of that pipeline.)

This example would pre-set a variable to the username of the current user.

    Pipeline.PipelineCreated += (s, e) =>
    {
        e.Pipeline.SetVariable("username", Membership.GetUser().UserName);
    };

## Managing Available Filters

All available filters can be found under the `Pipeline.CommandMethods` method (this is admittedly inconsistent nomenclature which needs to be fixed).

To add new filters, see [[Writing Filters]].

Filters can be removed from the pipeline, if default filters are undesirable. This can be done individually, or by entire category:

```
Pipeline.RemoveFilter("Sql.GetXml");
Pipeline.RemoveFilterCategory("Sql");
```