![](https://deanebarker.github.io/Denina-Sharp/images/denina-logo.png)

Denina is a [domain-specific language (DSL)](https://en.wikipedia.org/wiki/Domain-specific_language) implemented in C# that is designed to allow CMS editors to have limited, sandboxed scripting capabilities.

[Watch a quick (2:06) video demonstrating Denina in an Episerver CMS implementation.](https://vimeo.com/274172854)

Here's an example of something an editor might do with Denina:

````
# Get a remote web page
Http.Get -url:http://denina.org

# Extract the TITLE and main content to variables
Html.Extract -path:title => $title
Html.Extract -path:main => $main

# Format in a simple HTML structure
Text.Format -template:"
  <article>
    <h1>{title}<h1>
    {main}
  </article>"

# Output the result to the page (implied)...
````

[DeninaSharp](https://github.com/deanebarker/Denina-Sharp) is a library that must be implemented for a particular CMS. There is currently an implementation for [[Episerver|Episerver Script Block]] and another one in the works for [[Umbraco]].

## How do I learn about Denina?

There are two "levels" on which Denina operates.

* [[Denina for Developers]]    
Developers will implement Denina into their CMS, to allow editors to execute scripts.
* [[Denina for Editors]]    
Editors will work with Denina commands to generate output. _This requires that Denina is installed and running in your CMS._