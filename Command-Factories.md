A Command Factory is -- literally -- a factory that generates commands. More specifically, it's a method that, when invoked, returns one or more commands for inclusion in a pipeline. A Command Factory is itself invoked through a command. So, an editor can invoke a command which generates new commands and substitutes them for itself.

There are two reasons for using a Command Factory:

1. **Command inclusion.** You can create "includes," where common script elements are stored in a single location and "patched in" to other scripts. Put another way, a single command can "expand" to multiple commands.
2. **Command aliasing.** Complicated commands or command sequences can be aliased to more simple forms that your editors can more easily work with.

A Command Factory is mapped to a command pattern, either literally or using wildcards. For instance:

```c#
Pipeline.AddCommandFactory("MyCategory.MyCommandName", (command) =>
{
  return [one or more new commands];
});
```

Now, when pipeline execution encounters `MyCategory.MyCommandName` (exactly), it will invoke the Command Factory method, passing it the entire `MyCategory.MyCommandName` command (the category, command name, and all arguments), and insert all the command(s) the Command Factory returns.

To make it more clear, let's write a simple file inclusion Command Factory.

```c#
Pipeline.AddCommandFactory("Include.FromFile", (command) =>
{
  var path = command.GetArgument("path");
  var includedCommandString(Path.Combine(AppDomain.Current.BaseDirectory, path));
  return PipelineCommandParser.ParseCommandString(includedCommandString);
}
```

Editors can now write a series of commands in a separate file, and include them in a script like this:

```
Include.FromFile -path:my-commands.dna
```

When the pipeline encounters `Include.FromFile` it will pass the entire command to the Command Factory, patch in the commands that were returned, and delete the original command. The result is an included script file.

The command that invokes a Command Factory doesn't have to be an actual command. In fact, it _shouldn't_ be an actual command because that would effectively "hide" that command -- when encountered, it would always execute the Command Factory and be replaced.

Instead, the Command Factory command can simply be an arbitrary text string that serves as a "placeholder" for the Command Factory method. It's never used to find a matching filter. It exists solely to be replaced by "real" commands.

Command patterns can be wildcarded using `*` for multiple characters and `?` for single characters. To demonstrate, here is a Command Factory that simplifies database access:

```c#
Pipeline.AddCommandFactory("*Database.Get*", (command) => {

  // Parse out the connection string from the category
  var connectionString = command.NormalizedCommandName.Split(".".ToCharArray()).First().Replace("database", string.Empty);

  // Parse out the table from the command name
  var table = command.NormalizedCommandName.Split(".".ToCharArray()).Last().Replace("get", string.Empty);

  // Get the WHERE and the ORDER BY with defaults if not provided
  var where = command.GetArgument("where", "1=1");
  var sort = command.GetArgument("sort", "1");
  var limit = command.GetArgument("limit", int.MaxValue.ToString());

  // Form the SQL
  var sql = $"SELECT TOP {limit} * FROM {table} WHERE {where} ORDER BY {sort}";

  // Create the new command string, parse it, and return the results
  var commandString = $"Sql.GetXml -connection:{connectionString} -sql:\"{sql}\"";
  return PipelineCommandParser.ParseCommandString(commandString);
});
```

Using this, an editor could query a database table like this:

```
CrmDatabase.GetContacts -where:"title LIKE '%manager%' -sort:"LastName,FirstName"
```

Effective, any valid, authorized connection string name plus the word "Database", followed by a dot, and the word "Get" followed by a table name (well, followed by _anything_ really, but clearly it will throw an error without a valid table name)

```
ErrorDatabase.GetErrors -sort:"created DESC" -limit:25
EmployeeDatabase.GetEmployees -where:"id = $get_id"
```

(If you're freaked out about SQL injection right now, here a couple things to know: (1) this is just an example which you can tighten up to your level of comfort, and (2) I invite you to read the opening paragraphs of the [[Database Queries]] tutorial -- if your editors are connecting via credentials that would enable them to do damage, then that's a problem.)

Command Factories can return multiple commands, so a single command can be "expanded" to do more complex operations. For example:

```c#
Pipeline.AddCommandFactory("Html.GetSimplifiedWebPage", (command) =>
{
  var commands = new List<string>() {
    $"Http.Get -url:{command.GetArgument("url")}",
    "Html.Extract -path:title => $title",
    "Html.Extract -path:main => $body",
    @"Template.FromText -template:""<html><head><title>{{ vars.title }}</title></head><body>{{ vars.body }}</body></html>"""
  };
  return PipelineCommandParser.ParseCommandString(string.Join(Environment.NewLine, commands));
}
```

It's important to understand that commands returned from a Command Factory do not execute _then_ return -- they're simply returned unexecuted by the Command Factory and inserted before the pipeline executes. They execute as part of the pipeline to which they're inserted, have access to all variables set before them, and can set variables to be used by commands that come after them.

You can also use command factories to pre-empt commands and force values. For instance, if you don't want your editors to alter the connection of a SQL query:

```c#
Pipeline.AddCommandFactory("Sql.*", (command) =>
{
  command.CommandArgs["connection"] = "myconnectionstring";
  return new List<PipelineCommand>() { command };
}
```

In this case, any command which begins with `Sql.` will execute a Command Factory that will "force-fed" it a `connection` argument, then return the same command. (Note that this is something that could also be done in the `OnFilterExecuting` event.)

Some other things to know:

* Command Factories "resolve" on the initial execution of the pipeline, and stay resolved. When a command mapped to a Command Factory is encountered, and the factory method is executed, the initial command is replaced and future executions of the same pipeline _will not know it was ever there_. If you re-use the same pipeline objects for multiple executions, and some state changes that would modify the function of the factory method, this change will not be reflected in future executions.
* The output of Command Factories does not cache. So if you do _not_ re-use the same pipeline object, and thereby force the Command Factory to invoke every time, excessive IO will damage the performance of a pipeline. If you use an IO-bound operation in a Command Factory (an HTTP request, for example), then it's recommend that you implement some level of caching.
* Commands returned from a Command Factory will themselves be evaluated for Command Factory patterns. For example, it's possible to do a "nested include," where a Command Factory returns a command which also invokes a Command Factory. However, note that _there is no protection against recursion or circular references_. You need to track and handle this possibility in your Command Factory.

## PipelineCommand.GetLogicHashCode()

To help with tracking potential circular references, the `PipelineCommand` object has a `GetLogicHashCode` method. This simply concatenates...

1. The normalized command name (so, `CategoryName.CommandName` in lower-case)
2. A string of all arguments and values, in alphabetical order

...then returns the `GetHashCode` value for that string.

In theory, this should result in a unique hash code value for every combination of command name and arguments, which collectively constitute the "logic" of a command. If two commands return the same `GetLogicHashCode` value, it can be assumed they will invoke the same functionality. Consequently, if a Command Factory returns a command with the same logical hash code as itself, there's a good chance you're going to have a circular reference.