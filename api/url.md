<generated>
<h1>Url</h1>
<p>Working with URLs.</p>

<ul>
	
	<li><a href="#AddQuerystringArg">AddQuerystringArg</a></li>
	
</ul>

<hr>


	<a name="AddQuerystringArg"></a>
	<h2>AddQuerystringArg</h2>
	<p>Adds a querystring argument (key/value pair) to a URL.</p>

	<h3>Arguments</h3>
	<table class="denina-arguments table">
		<colgroup>
			<col class="name">
			<col class="req">
			<col class="desc">
		</colgroup>
		<tbody>
		<tr>
			<th>Name</th>
			<th>Required</th>
			<th>Description</th>
		</tr>

			
			<tr>
				<td>key</td>
				<td>true</td>
				<td>The key for the pair.</td>
			</tr>
			
			<tr>
				<td>value</td>
				<td>true</td>
				<td>The value for the pair.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>http://denina.org</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Url.AddQuerystringArg -key:a -value:b</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>http://denina.org?a=b</td>
				</tr>
			
		</tbody>
	</table>

</generated>