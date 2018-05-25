The `Template` set of filters provides an interface to the [DotLiquid](http://dotliquidmarkup.org/) templating system. This is a full-featured .NET implementation of the Liquid templating system for Rails.

A large amount of processing can be done in DotLiquid. It has token replacement, conditionals, looping, etc. In many cases, a series of Denina filters will simply dump raw data into a `Template` filter to be refined for display in DotLiquid code.

First, let's assume we have some simple text:
```
Sql.GetXml -connection:MyDb -select:"SELECT FirstName + ' ' + LastName AS Name FROM Contacts WHERE id = @get_id"
Xml.Extract -path:/rows/row/Name
Template.FromText -template:"Hi, my name is {{ data }}."
```

`Template.FromText` injects the input text into the template as a variable called `data`. This might result in the following output:

```
Hi, my name is James Bond.
```

Usage of `Template.FromText` might be rare, because a simple chunk of text is easier to format by other means. But it would give us the ability to do some conditionals. For example, consider this template:

```
Hi, my name is {{ data }}. {% if data == "James Bond" %}I am a secret agent.{% endif %}
```

(Helpful note: in DotLiquid, double braces (`{{...}}`) always mean _something will be output_ where a brace-percent structure (`{%...%}`) represents logical operation with _no output_.)

We could also do advanced formatting. To expand on an example in [[Database Queries]], we ended up with the number "1347" which we formatted via `Text.Format`. With DotLiquid, we could do number formatting and label pluralizing:

```
<div class="contact_count">
  There are {{ data |number: "#,##" }} {{ data | pluralize: "contact", "contacts" }} in the database.
</div>
```

To ease the usage of DotLiquid, a data structure was developed to manipulate XML data inside the template. Thus, data returned from XML documents (or `Sql.GetXml`; see [[Database Queries]]) is quite easy to work with (To Do: do the same with JSON data).

Consider this sample XML, from an example in [[Database Queries]]. 

```
<rows>
  <row>
   <FirstName>James</FirstName>
   <LastName>Bond</LastName>
  <row>
  [...]
</rows>
```

We can inject this into a template as XML, using `Template.FromXml`. When we do this, _the root element becomes the `data` element_, and we can navigate the document from there:

```
<ul>
  {% for contact in data.list-row %}
    <li>{{ contact.FirstName }}</li>
  {% endfor %}
</ul>
```

Generally, "dot notation" is used to navigate through elements, with some "magic prefixes":

* `list-[element name]` will return a collection of elements. In example above, the root element of `rows` is represented by the `data` variable in the template, and our request for `list-row` means, effective, "Give me a collection of all `row` elements under `rows`. Inside the loop, the `contact` variable is now the `row` element, which we can navigate further.
* `attr-[attribute name]` will return the value of an attribute from the current element. So, `data.row.FirstName.attr-type` would give us the value of an attribute named `type` on the first `FirstName` element in our recordset.

For more advanced querying of XML, we can execute raw XPath:

```
{% for contact in data.xpath[//row] %}
[...]
{% endfor %}
```

Finally, we would likely never provide a DotLiquid template inline, as they can get long and unmanageable as a raw argument. In most cases, a file-based template would be read into a variable, then injected via variable replacement.

```
[other commands here]
File.Read -file:my-template.html => $template
Template.FromXml -template:$template
```