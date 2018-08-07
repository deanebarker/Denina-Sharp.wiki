A Command Factory is -- literally -- a factory that generates commands. More specifically, it's a method that returns one or more commands for inclusion in a pipeline. A Command Factory is itself invoked through a command -- an editor can invoke a command which generates new commands and substitutes them for itself.

There are several reasons for using a Command Factory:

1. **Command Inclusion.** You can create "includes," where common script elements are stored in a single location and "patched in" to other scripts.
2. **Command Aliasing.** A command can be aliased to a more simple form that your editors can more easily work with.
3. **Command Expansion.** A single command can be turned into multiple commands to encapsulate more complicated functionality
4. **Command Coercion.** A command can be intercepted and forced into certain argument values or configurations.

A Command Factory is mapped to a command pattern, either literally or using wildcards. For instance:

```c#
Pipeline.RegisterCommandFactory("MyCategory.MyCommandName", (command) =>
{
  return [one or more new commands];
});
```

Now, when pipeline execution encounters `MyCategory.MyCommandName` (exactly), it will resolve this to the Command Factory method, passing it the entire command, and insert all the command(s) the Command Factory returns.

Command Factories execute on the initial execution of a pipeline. When a command mapped to a Command Factory is encountered, and the factory method is executed, the initial command is replaced and future executions of the same pipeline _will not know it was ever there_. If you re-use the same pipeline object for multiple executions, and some state changes that would modify the function of the factory method, this change will not be reflected in future executions.

Commands returned from a Command Factory will themselves be evaluated for Command Factory patterns. For example, it's possible to do a "nested include," where a Command Factory returns a command which also invokes a Command Factory. However, note that _there is no protection against recursion or circular references_. You need to track and handle this possibility in your Command Factory. (See [GetLogicHashCode](#pipelinecommandgetlogichashcode) below for a method to help with this.)

Commands returned from a Command Factory do not execute _then_ return -- they're simply returned unexecuted by the Command Factory and inserted before the pipeline executes. They execute in the scope the pipeline to which they're inserted, have access to all variables set before them, and can set variables to be used by commands that come after them. (Put another way: they're like an old-school server-side include in a web script.)

The command that invokes a Command Factory doesn't have to be an actual command. In fact, it usually _shouldn't_ be an actual command because that would effectively "hide" that command -- when encountered, it would always execute the Command Factory and be replaced. (One exception: when using a Command Factory to coerce an existing command; see example below.)

## Example: Command Inclusion

Let's write a simple file inclusion Command Factory.

```c#
Pipeline.RegisterCommandFactory("Include.FromFile", (command) =>
{
  // Clearly, you're gonna want to error-check all this...
  var path = command.GetArgument("path");
  var includedCommandString = File.ReadAllText(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, path));
  return PipelineCommandParser.ParseCommandString(includedCommandString);
});
```

Editors can now write a series of commands in a separate file, and include them in a script like this:

```
Include.FromFile -path:my-commands.dna
```

When the pipeline encounters the command `Include.FromFile`, it will pass the entire command to the Command Factory, patch in the commands that were returned, and delete the original command. The result is an included script file.

## Example: Command Aliasing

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

Effectively, any valid, authorized connection string name plus the word "Database", followed by a dot, and the word "Get" followed by a table name (well, followed by _anything_ really, but clearly it will throw an error without a valid table name)

```
LogDatabase.GetErrors -sort:"created DESC" -limit:25
EmployeeDatabase.GetEmployees -where:"id = $get_id"
```

(If you're freaked out about SQL injection right now, here a couple things to know: (1) this is just an example which you can tighten up to your level of comfort, and (2) I invite you to read the opening paragraphs of the [[Database Queries]] tutorial -- if your editors are connecting via credentials that would enable them to do damage, then that's a problem.)

## Example: Command Expansion

Command Factories can return multiple commands, so a single command can be "expanded" to do more complex operations. For example:

```c#
Pipeline.RegisterCommandFactory("Html.GetSimplifiedWebPage", (command) =>
{
  var commands = new List<string>() {
    $"Http.Get -url:{command.GetArgument("url")}",
    "Html.Extract -path:title => $title",
    "Html.Extract -path:main => $body",
    @"Template.FromText -template:""<html><head><title>{{ vars.title }}</title></head><body>{{ vars.body }}</body></html>"""
  };
  return commands.SelectMany(c => PipelineCommandParser.ParseCommandString(c));
});
```

Since these commands are returned to the pipeline unexecuted, the `$title` and `$body` variables will still be available to subsequent commands.

## Example: Command Coercion

You can use command factories to pre-empt commands and "coerce" certain argument values, then return the same command as a one-item collection.

For instance, if you don't want your editors to alter the connection of a SQL query:

```c#
Pipeline.RegisterCommandFactory("Sql.*", (command) =>
{
  if (command.HasArgument("connection"))
  {
    throw new DeninaException("You are not allowed to set the value of the \"connection\" argument");
  }
  command.CommandArgs.Add("connection", "MyConnectionString");
  return new[] { command };
});
```

In this case, any command which begins with `Sql.` will execute a Command Factory that will "force-feed" it a `connection` argument, then return the same command -- albeit modified -- to the calling script.

(Note that this is something that could also be done in the `OnFilterExecuting` event, however a Command Factory ensures that it's specified to those commands, rather than a generic event for any filter.)

## Logging

When commands are inserted into the calling pipeline, the text of the command which invoked the Command Factory is transferred to the `CommandFactorySource` property, so the command has a record of whence it came.

Each time the command executes, this value is transferred to the `CommandFactorySource` property of the `ExecutionLog` object, so the record of that command's execution can be traced back to the Command Factory which generated it.

It's important to note that there is _no other_ record of the existence of a Command Factory in the `LogEntries` of a pipeline execution.

## PipelineCommand.GetLogicHashCode()

To help with tracking potential circular references, the `PipelineCommand` object has a `GetLogicHashCode` method. This simply concatenates...

1. The normalized command name (so, `CategoryName.CommandName` in lower-case)
2. A string of all arguments and values, in alphabetical order

...then returns the `GetHashCode` value for that string.

In theory, this should result in a unique hash code value for every combination of command name and arguments, which collectively constitute the "logic" of a command. If two commands return the same `GetLogicHashCode` value, it can be assumed they will invoke the same functionality. Consequently, if a Command Factory returns a command with the same logical hash code as itself, there's a good chance you're going to have a circular reference.