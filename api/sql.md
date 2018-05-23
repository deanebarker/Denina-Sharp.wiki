<generated>
<h1>SQL</h1>
<p>For working with SQL databases.</p>

<ul>
	
	<li><a href="#GetXml">GetXml</a></li>
	
	<li><a href="#GetTable">GetTable</a></li>
	
</ul>

<hr>


	<a name="GetXml"></a>
	<h2>GetXml</h2>
	<p>Executes SQL against the specified connection string and returns an XML recordset.</p>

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
				<td>connection</td>
				<td>true</td>
				<td>The name of a connection string key from the application configuration. This connection string name must be enabled via a Sql.AllowedConnectionStrings setting. Alternately, this can be a raw connection string.</td>
			</tr>
			
			<tr>
				<td>sql</td>
				<td>false</td>
				<td>The SQL to execute. If omitted, the input string will be used.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>SELECT * FROM TableName</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Sql.GetXml -connection:myConnectionString</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(An XML string)</td>
				</tr>
			
				<tr class="input">
					<th>Input</th>
					<td>(None)</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Sql.GetXml -connection:myConnectionString -sql:"SELECT * FROM TableName"</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(An XML string)</td>
				</tr>
			
		</tbody>
	</table>

	<a name="GetTable"></a>
	<h2>GetTable</h2>
	<p>Executes SQL against the specified connection string and returns an HTML table of the results. TH tags contain the field names of the returned dataset and each TD and TH has a CSS class of "column-field-name" for styling.</p>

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
				<td>connecton</td>
				<td>true</td>
				<td>The name of a connection string key from the application configuration. This connection string name must be enabled via a Sql.AllowedConnectionStrings setting. Alternately, this can be a raw connection string.</td>
			</tr>
			
			<tr>
				<td>sql</td>
				<td>false</td>
				<td>The SQL to execute. If omitted, the input string will be used.</td>
			</tr>
			
			<tr>
				<td>class</td>
				<td>false</td>
				<td>A CSS class name for the TABLE tag.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>SELECT * FROM TableName</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Sql.GetXml -connection:myConnectionString</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(An HTML table)</td>
				</tr>
			
				<tr class="input">
					<th>Input</th>
					<td>(None)</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Sql.GetXml -connection:myConnectionString -sql:"SELECT * FROM TableName" -class:table</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(An HTML table with a "class" attribute of "table")</td>
				</tr>
			
		</tbody>
	</table>

</generated>