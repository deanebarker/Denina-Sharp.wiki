<generated>
<h1>JSON</h1>
<p>Working with JSON data.</p>

<ul>
	
	<li><a href="#Extract">Extract</a></li>
	
</ul>

<hr>


	<a name="Extract"></a>
	<h2>Extract</h2>
	<p>Retieves the valud at a defined "path" into the JSON object.</p>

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
				<td>path</td>
				<td>true</td>
				<td>A valid JSON path, as accepted by the Newtonsoft JObject.SelectToken method (see: http://www.newtonsoft.com/json/help/html/SelectToken.htm).</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>{
  "person": {
    "name": "James Bond"
  }
}</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Json.Extract -path:person.name</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>James Bond</td>
				</tr>
			
		</tbody>
	</table>

</generated>