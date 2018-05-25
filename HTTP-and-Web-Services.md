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

(Large-scale formatting of text like this could be tedious. More filter, you would use [DotLiquid](http://dotliquidmarkup.org/) via the [[Template Filters]].)