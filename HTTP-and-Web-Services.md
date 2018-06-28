To call any URL, use `Http.Get`. It can either take the URL explicitly, via the `-url` argument, or, if none is provided, it will assume the currently active text is a URL and attempt to call it (this would be rare):

```
Http.Get -url:http://gadgetopia.com
```

`Http.Get` returns the text downloaded from the URL, without regard to what it actually is (HTML, XML, JSON, etc.). It's assumed that _you_ know what it is and are prepared to deal with it in subsequent filters.

In most cases, you wouldn't output the entire result as it represents a complete web page, but you would extract sections of it for display. All the extraction and processing in [[File Inclusion]] applies here, but very commonly, you would extract the contents of the `BODY` tag:

```
Http.Get -url:http://gadgetopia.com
Html.Extract -path:body
```

Using variables, you can extract pieces of the document then reorganize them:

```
Http.Get -url:http://gadgetopia.com
Html.Extract -path:title => $title
Html.Extract -path:main => $main
Text.Format -template:"<h1>{title}</h1>{main}"
```

The output of the extractions in lines #2 and #3 are redirected to variables, so _they do not change the active text_. Thus, the extraction in line #3 still has the entire HTML available to work with.

(Large-scale formatting of text like this could be tedious. More commonly, you would use [DotLiquid](http://dotliquidmarkup.org/) via the [[Template Filters]].)

## Proxying HTTP Requests

`Http.Proxy` is intended to "pass through" the inbound request to another URL. By providing a `-url` parameter, most aspects of the current request will be copied to a new request with a modified URL.

(Note: clearly, `Http.Proxy` will only work when Denina is implemented in a CMS, as it requires an inbound request. If `HttpContext.Current` is null, this filter will throw an exception.)

For instance, to "remote control" the search results on another site:

```
Http.Proxy -url:http://gadgetopia.com/search -get:q
```

Assume the inbound request to the page holding our Denina script is at `http://example.com/search?q=foo`. A new request will be formed, similar the inbound request, with with the new URL: `http://gadgetopia.com/search?q=foo`.

Notice how the `q` querystring param has been copied over since we specified that in the `-get` argument. We can authorize other elements of the inbound request to be copied to the new request using these arguments: `-post` for form fields, `-header` for HTTP headers, and `-cookie` for request cookies.

As with the prior example, we would usually extract a portion of the page for display. In the below example, we will extract the search results (which contains the search form itself), then change the action on the form to be relative (without a domain). Since the search form will be embedded in _our_ page, and it has a relative URL as its target, it will now submit back to our page so we can re-proxy all the additional form submissions.

```
Http.Proxy -url:http://gadgetopia.com/search -get:q
Http.Extract -path:div#search_form
Html.SetAttribute -path:form -attribute:action -value:/search
```

With this, we can embed a search form and results from a remote site.

* Next: [[Database Queries]]