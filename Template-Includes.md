This can be set-up completely "outside" of Denina, through standard DotLiquid functionality. The key is to create a "virtual file system," which is just a single class with a single method. 

In this example, we'll create a class that holds templates in a dictionary. (Clearly, you're going to want some error-checking in here...)

```c#
public class MemoryFileSystem : IFileSystem
{
	public Dictionary<string,string> Templates { get; set; }
	
	public MemoryFileSystem()
	{
		Templates = new Dictionary<string,string>();
	}
	
	public string ReadTemplateFile(Context context, string templateName)
	{
		return Templates[templateName];
	}
}
```

We can instantiate this object in a bootstrap method (such as `Application_Start`), add some template strings to it, then set it as the `FileSystem` on the `Template` class.

```c#
var fs = new MemoryFileSystem();
fs.Templates.Add("header","<h1>This is the header</h1>");

Template.FileSystem = fs;
```

Then, when using the `include` template tag, we can refer to a known dictionary key:

```
{% include header %}
Hello {{ vars.name }}.
```

If we call this template:

```
Core.SetVar -var:name -value:"James Bond"
Template.FromText -template:[insert above template here]
```

The result is:

```html
<h1>This is the header</h1>
Hello James Bond.
```