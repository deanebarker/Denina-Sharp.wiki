To execute a pipeline, simply (1) create the `Pipeline` class with a set of commands, and (2) pass a string to the `Execute` method. It will return the result

    var pipeline = new Pipeline("Text.Append -suffix:Bond.");
    var result = pipeline.Execute("My name is Bond. James ");
    // result: "My name is Bond. James Bond."

Commands are delimited by a newline. They can be added individually as well:

    var pipeline = new Pipeline();
    pipeline.AddCommand("Text.Append -suffix:Bond.");

If desired, `PipelineCommand` objects can be created manually, rather than parsed from a string:

    var command = new PipelineCommand();
    command.CommandName = "Text.Append";
    command.CommandArgs.Add("suffix", "Bond.");
	
    var pipeline = new Pipeline();
    pipeline.AddCommand(command);

## Variables

Variables can be pre-set, either globally or for a specific pipeline.

    Pipeline.SetGlobalVariable("name", "James Bond");

That variable would be in _all_ pipelines.

    var pipeline = new Pipeline();
    pipeline.SetVariable("name", "James Bond")

This variable would only be available in executions of _this_ particular pipeline.

## Events

The `PipelineComplete` event is static, and runs whenever _any_ pipeline is finished executing. You can modify what it returns before final output.

    Pipeline.PipelineComplete += (s,e) => {
      e.Value = e.Value + " God save the Queen.";
    };

    var pipeline = new Pipeline("Text.Append -suffix:Bond.");
    var result = pipeline.Execute("My name is Bond. James ");
    // result: "My name is Bond. James Bond. God save the Queen."

This example would add static output to the result of every single pipeline execution.

The `PipelineCreated` event is static, and runs when a new pipeline is created.

    Pipeline.PipelineCreated += (s, e) =>
    {
        e.Pipeline.SetVariable("username", Membership.GetUser().UserName);
    };

This example would pre-set a variable to the username of the current user.