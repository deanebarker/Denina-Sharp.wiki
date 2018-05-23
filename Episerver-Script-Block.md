Denina script can be executed inside of an EPiServer installation by means of the Text Include Block.  This block is available via Nuget (it bundles DeninaSharp as a dependency):

    PM> Install-Package EPiServerDeninaBlock

The block provides the following functionality:

* Two new commands for acquiring text: EPiServer.ReadLocalMedia and EPiServer.ReadParentMedia for reading the contents of files attached to the block, or to the page on which the block is embedded, respectively.
* A property for CSS which is injected and scoped to the block container (browser support is thin; see HTML Style Scoped Attribute)
* A property for extended template code (or any other use, really), the contents of which are provided to the script via a `$__template` variable value.
* The ability to cache the results for a period of X minutes.  This cache is invalidated whenever any of the properties of the block change.
* The ability to control error handling.  Exceptions can thrown, suppressed, written to HTML comments, replaced with provided text, etc.