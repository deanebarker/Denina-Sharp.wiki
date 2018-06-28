When querying a database, you must ensure you have an authorized connection string stored in the `Sql.AllowConnectionStrings` variable (see [[Configuration]]). Any of the `Sql` filters will ensure that your stated connection string is in this variable (or that the variable equals `*` which means _all_ connection strings are allowed -- clearly, this is not recommended).

A best practice is to have a specific connection string just for Denina usage. This should connect as a user with read-only rights to only the specific tables or views you want to allow editors to query. Permissions in SQL Server are extremely granular and can be granted down to the column level. It would even be advisable to create specific views or table-function stored procedures to strictly limit the data which can be accessed.

(Long story short: if the idea of letting editors query your database causes you stress, _then you're probably just giving them too much access_. There are multiple tools in SQL Server that allow you to effectively sandbox a connection string.) 

In the examples below, we're assuming that we have authorized a safe connection string named `MyDb`.

The simplest way to display information out of a database is via `Sql.GetTable`.

```
Sql.GetTable -connection:MyDb -sql:"SELECT FirstName as 'First Name', LastName as 'Last Name' FROM Contacts"
```

This will return an HTML table representing the SQL dataset. It will conform to HTML standards, complete with usage of `TH`, `THEAD`, and `TBODY` sections. An optional `-class` argument will place a CSS class on the main `TABLE` tag. Additionally, column names will be embedded as class names on the columns. The result might look like this:

```
<table class="table">
  <thead>
    <tr>
     <th class="column-first-name">First Name</th>
     <th class="column-last-name">Last Name</th>
    </tr>
   </thead>
   <tbody>
     <tr>
      <td class="column-first-name">James</td>
      <td class="column-last-name">Bond</td>
     </tr>
     [...]
   </tbody>
</table>
```

To get more general SQL results, use `Sql.GetXml`, which will return a SQL query as XML, using SQL Server's built-in XML rendering. Specifically, this construct will be appended to your provided SQL query:

```
FOR XML PATH, ROOT('rows'), ELEMENTS XSINIL"
```

* See [the Microsoft documentation](https://docs.microsoft.com/en-us/sql/relational-databases/xml/for-xml-sql-server?view=sql-server-2017) on `FOR XML`

Using the above example SQL (without the column aliasing), this would return an XML document that looks like this:

```
<rows>
  <row>
   <FirstName>James</FirstName>
   <LastName>Bond</LastName>
  <row>
  [...]
</rows>
```

Using this XML, we can extract information for display. For example:

```
Sql.GetXml -connection:MyDb -sql:"SELECT COUNT(*) AS ContactCount FROM Contacts"
Xml.Extract -path://ContactCount => $count
Text.Format -template:"There are {count} contacts in the database."
Html.WrapTag -tag:div -class:contact_count
```

The XML returned from the `Sql.GetXml` in step #1 might return something like this:

```
<rows>
  <row>
    <ContactCount>1347</ContactCount>
  </row>
</rows>
```

And our final output would look like this:

```
<div class="contact_count">
  There are 1347 contacts in the database.
</div>
```

When used in a CMS (so, an active `HttpContext` is detected), inbound querystring parameters will be made available as SQL parameters, prefixed with 'get_`. So in the case of this URL:

```
http://example.com/contacts?id=123
```

We can do this:

```
Sql.GetXml -connection:MyDb -sql:"SELECT * FROM Contacts WHERE id = @get_id"
```

The `@get_id` would be parameterized with the value `123` from the querystring.

* Next: [[Advanced Templating]]