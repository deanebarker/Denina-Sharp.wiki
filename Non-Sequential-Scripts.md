Using variables and some special commands, it's possible to break the "sequential-ness" of the pipeline. While Denina will never be a full programming language, the pipeline can be constraining sometimes.

There are two special commands that will move the input text into and out of variables.

* `ReadFrom`: read the contents of a variable into the input text
* `WriteTo`: write the input text into a variable

Using these, we can effectively build smaller pipelines by "bookending" commands with variable read and writes. Consider the following script:

```
# Read a web page and extract some values into variables
Html.Get -url:http://example.com
Html.Extract -path:title => $title
Html.Extract -path:main => $body

# Work on the title
ReadFrom title
Text.Replace -old:foo -new:bar
WriteTo title

# Work on the body
ReadFrom body
Html.Wrap -tag:div
Html.SetAttribute -path:form -attribute:action -value:""
WriteTo body

# Now template both
Text.Format -template:<h1>{title}</h1><main>{body}</main>
```

Clearly, this a little contrived. But the important point is that we created two variables early in the script, then used `ReadFrom` and `WriteTo` to bookend smaller sets of commands and worked on only the values of those variables, the saved the results back to those variables.

* Next: [[Debugging Scripts|Debugging]]


