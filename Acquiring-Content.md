The general idea of a pipeline is that data is thrown "down the pipe," which would mean that data is provided to the first step in the pipeline.

However, when used in a CMS environment, initial data is not normally provided to a Denina pipeline. Rather, the first filter in a pipeline _acquires data from some source_, then subsequent filters progressively modify that data.

This is conceptually correct, because the first filter is technically provided with data consisting of _nothing_ -- an empty string of text. It "modifies" this by replacing it with _something_.

There are multiple filters for acquiring content, but most fit into three common methods:

1. **Reading a file-based resource**    
Content can be read from files on the file system (`File.Read`) or from files stored in the CMS (`Episerver.ReadLocalMedia` for one example).
2. **Making an HTTP request**  
Content can be read from an URL-based resource via `Http.Get` or `Http.Proxy`. The text returned -- be it HTML, JSON, XML, or anything else -- is read into the filter as input.
3. **Reading CMS content**  
CMS implementations might expose filters to read data from managed content in the CMS. For example, `Episerver.ReadLocalProperty`

* Perhaps look through [[File Filters]] or [[HTTP Filters]] for more examples and ideas

Normally, when a filter is designed to acquire content, it doesn't matter what is passed to the filter as input, _because the filter will replace it_.

There are occasional exceptions -- for example if the input passed to `Http.Get` is a valid URL, and a `url` argument is not specified, the filter will make the request to the input URL. But generally, filters such as these are meant to be executed _first_ in a pipeline. They are the "base" which provides the content on which every other filter operates.

* See [[Examples and Tutorials|Examples]] for myriad ways content can be modified after the initial acquisition

* Next: [[Variables]]