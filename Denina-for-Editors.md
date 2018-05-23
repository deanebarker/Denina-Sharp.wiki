Denina is a system for altering text iteratively and cumulatively, via a "pipeline." A pipeline is a series of steps or "filters." There are several pre-configured filters available, and it's easy to write your own.  Once a pipeline has been configured, text goes in one "end," is successively modified step-by-step, until a result comes out the other end.

## Configuring a Pipeline

Filters are created and configured using a simple, concise language. Each filter is specified on a separate line. Each filter has a name, and a series of arguments which affect how it operates. Filters are executed from top to bottom.

    Category.Step1Name -Argument1Name:Argument1Value -Argument2Name:Argument2Value
    Category.Step2Name -Argument1Name:Argument1Value -Argument2Name:Argument2Value

Pretend for a moment that we have our name in a text string ("Deane"). We want to add some other text to this, and then format that for HTML.

To do this, we can create these filters:

    Text.Prepend -text:"My name is: "
    Text.Append -text:"."
    Html.Wrap -tag:p

What this says, in order, is:

1. Put the text "My name is: " before the input (what we pass into the pipeline -- our name)
2. Put a period after the result of #1
3. Wrap the result of #2 in P tag
4. Return the result of #3 (this step is implied -- the pipeline always returns the result of the last operation)

The "Text" and "Html" prefixes specify the category the filter is in. Filters are grouped into categories to avoid name collision -- two filters being named the same thing. For example, both the "Html" category and "Xml" category have a filter named "Extract."

The "Prepend", "Append", and "Wrap" tokens are the actual filters in those categories.

For each filter, we're including extra data ("arguments") to tell the filter how to run.  Each argument is preceded by a dash, then the name of the argument, a colon, and the value of the argument.

Notice that each filter expands or builds on the result of the previous filter. The input that goes into #1 gets passed down the pipe and altered, step after step.

If we pass "Deane" to the pipeline, it comes out:

    <p>My name is Deane.</p>

If we pass "Annie" (my wife, incidentally) to the same pipeline, we'd get...

    <p>My name is Annie.</p>

Once the pipeline is configured, it stands ready for us to "throw" what ever we like down it. We could pass the entire text of "War and Peace" down this same pipeline and it would come out.

    <p>My name is Well, Prince, so Genoa and Lucca are now ...</p>

This is the traditional usage of a pipeline -- we have some text "in hand," and want to process it.

## Acquiring Text

While traditionally, we have text which we want to process, in many cases, we want to acquire text from some source -- from a file, from a web request, or some a managed content item. Denina has several filters which acquire text from "outside" the pipeline, then output that to the filters which follow it.

For instance, if we wanted to format and output the contents of a file on the file system, we could do something like this:

    File.Read -file:my-file.txt
    Text.Replace -old:foo -new:bar
    Text.Format -template:"The contents of the file are: {0}."
    Html.Wrap -tag:p

That would read in the contents of "my-file.txt," replace the string "foo" with "bar," drop the result into the middle of a sentence, and again wrap it in a P tag. In this case we don't pass anything into the pipeline -- it obtains text to work with in the first step. (If we did pass something in, it would simply get discarded and replaced in that first step.)

Filters in the "Http" category can make web requests, and filters in the "Html" category can manipulate HTML documents. Combine them, and you can do things like this:

    Http.Get -url:gadgetopia.com
    Html.Extract -xpath://title
    Text.Format -template:"The title of this web page is {0}."

Http.Get makes a GET request over HTTP to the URL specified in the first argument and returns the HTML. Html.Extract uses an external library to reach into the HTML and grab a value. Text.Format, as we saw before, wraps this value within other text.

## Variables

By default, a filter changes the active text and passes it to the next filter. However, the result of a filter can be instead redirected into variable which is stored for later use. This does not change the active text -- it remains unchanged.  The output of a filter is "diverted" into a variable instead of continuing down the pipeline.

You can direct the result of a filter to a variable by using the "=>" operator and a variable name at the end of a statement. Variable names start with a dollar sign ("$").

Here's an example of chaining filters and writing into and out of variables to obtain and format the temperature in Sioux Falls:

    Http.Get -url:http://api.openweathermap.org/data/2.5/weather?q=Sioux+Falls&mode=xml&units=imperial
    Xml.Extract -xpath://city/@name => $city
    Xml.Extract -xpath://temperature/@value => $temp
    Text.Format -template:"The temp in {city} is {temp}."
    Html.Wrap -tag:p -class:weather-data

The first command gets an XML document. The second command queries the XML using XPath, and sends the results to a variable named $city. Since the output of that filter was redirected to a variable, the active text remains the original full XML document from step #1 which is then still available to the third filter.

(Note that in this case, that XML document is going to be fully parsed twice from the string source, which may or may not work for your situation, performance-wise. Remember that filters only pass simple text, not more complex objects.)

The result of this pipeline is:

    <p class="weather-data">The temp in Sioux Falls is 37.</p>

Variables are mutable -- writing to the same variable multiple times simply resets the value each time.

Attempting to retrieve a variable before it exists will result in an error. Initialize variables to avoid this using InitVar:

    InitVar -var:myVar -var:myOtherVar
    This sets both $myVar and $myOtherVar to empty strings.

To manually set a variable value, use SetVar.

    SetVar -var:name -value:Deane

This sets the value of $name to "Deane".