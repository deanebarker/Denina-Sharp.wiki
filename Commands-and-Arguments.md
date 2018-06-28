Steps in a Denina pipeline are defined by a series of commands, each on a separate line (usually; see below for an exception). For example:

```
Step1
Step2
Step3
```

This is _not_ a valid Denina script (there is no command for `Step1`), but this represents its basic format. Data would be passed to `Step1` where it would be modified (or, more likely, `Step1` would acquire data from a source), and the output would be handed to `Step2` as input, which would output to `Step3`. The output of `Step3` would be considered the output of the Denina script itself.

Remember: _The output of the final step is output of the script itself._ This is always implied.

Commands have three parts:

1. A category name
2. A command name (separated from the category by a dot)
3. Optionally one or more arguments consisting of a name and (usually) a value

For example:

```
Text.Append -suffix:bar
```

1. Category Name: `Text`
2. Command Name: `Append`
3. Argument Name: `suffix`
4. Argument Value: `bar`

As might be obvious, this particular command simply adds the text string "bar" to whatever was passed in. If the prior step output "foo", then the output of the step above would be "foobar" and this value would become the input of the next filter.

* Note: there are two exceptions to the standard command format: `ReadFrom` and `WriteTo`; see [[Non-Sequential-Scripts]]

Categories exist to avoid naming conflicts between filters. For example, the filter `Extract` could be used with HTML, XML, or JSON, and therefore it requires the category prefix to clear up confusion (ex: `Html.Extract`).

The only time a category name is not required is for a handful of filters that manage aspects of the pipeline itself, such as the setting of variables. These are in the `Core` category. If a command doesn't have a category (detected by the lack of a dot), the category name of `Core` is simply prepended. So `SetVar` or `Core.SetVar` can be used interchangeably. For clarity and consistency, it's a best practice to always include the category.

Arguments are set apart from the command name and other arguments by whitespace.

Argument names begin with a dash/hyphen (`-`). Argument names will always be a single, contiguous word, without spaces.

Argument values are separated by the argument name with a colon( `:`). If an argument value has whitespace, the value must be enclosed in double quotes (`"..."`). If the argument value has a double-quote itself, that quote must be "escaped" by prepending it with a backslash (`\"`).

For example:

```
Text.Append -suffix:"He replied, \"My name is Bond. James Bond.\""
```

There can be an unlimited number of arguments. Many filters require more than one. Some arguments are required, some are optional, depending on the filter. Not supplying a required argument will cause an error and the end of script execution. 

* For a list of filters and their arguments, required and optional, see the generated API documentation; for example: [[HTML Filters]]

The order of arguments does not matter (usually, see below for an exception).

Some arguments can be repeated. For example, to initialize multiple variables at once:

```
Core.InitVar -var:foo -var:bar -var:baz
```

If a filter is expecting a single argument of a particular name, and multiple are provided, it will usually take the value of the _first correctly named argument_ and ignore the rest (so, `foo` in the above example). This is the aforemention exception where the order of arguments _does_ matter, but only because it's correcting for an error condition, since multiple arguments of the same name shouldn't have been specified in the first place.

All arguments are provided to the filter, which can choose how to accommodate them. The lack of a required argument will usually provoke an error, but the existence of an unknown argument will usually be ignored.

Normally, each command is on its own line. However, it is possible to stretch a command across more than one line, as long as the subsequent lines begin with one or more spaces. For example:

```
Text.Append -suffix:"
 Knock Knock.
 Who's there?.
 Bond.
 Bond who?
 James Bond.
 "
```

This could also be used to place each argument on its own line:

```
Text.Append
 -suffix:bar
 -argument2:foo
 -argument3:baz
```

(Note that there are no `argument2` and `argument3` for the `Text.Append` filter. This is merely illustrative.)

Remember that the line breaks will be passed to the filter, as they are part of the text. Some filters might need to take this into account.

It's recommended to use multi-line commands sparingly, on an exception basis, as the leading whitepace might be hard to see (sometimes exacerbated by a particular font), and this could be confusing.

Empty lines in a script will simply be ignored.

Lines beginning with the hash sign (`#`) are considered "commentary" and are also ignored.

Consider this script:

```
# Read in the file
File.Read -file:my-file.txt

# Replace the newlines
Html.LineBreaks

# Wrap in a DIV
Html.WrapTag -tag:div
```

The comments and empty lines are ignored, leaving just this executed as the actual script:

```
File.Read -file:my-file.txt
Html.LineBreaks
Html.WrapTag -tag:div
```

* Next: [[Acquiring Content]]