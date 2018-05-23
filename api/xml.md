<![CDATA[
<p>Working with XML strings.</p>

<ul>
	
	<li><a href="#Extract">Extract</a></li>
	
	<li><a href="#Transform">Transform</a></li>
	
	<li><a href="#FormatNodes">FormatNodes</a></li>
	
	<li><a href="#CountNodes">CountNodes</a></li>
	
</ul>

<hr>


	<a name="Extract"></a>
	<h2>Extract</h2>
	<p>Extracts a single value from an XML document parsed from the input string.</p>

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
				<td>xpath</td>
				<td>true</td>
				<td>The XPath identifying the desired XML node. The InnerText of the resulting node will be returned.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td><person>
  <name>James Bond</name>
</person></td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Xml.Extract -xpath://name</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>James Bond</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="Transform"></a>
	<h2>Transform</h2>
	<p>Transforms an XML document against an XSL stylesheet</p>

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
				<td>xslt</td>
				<td>true</td>
				<td>The raw XSLT to transform the input string.</td>
			</tr>
			
			<tr>
				<td>xml</td>
				<td>false</td>
				<td>The XML to transform.  If not provided, the XML is formed from the active text.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td></td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>File.Read xml-file.xml => $xml
File.Read xslt-file.xslt => $xslt
Xml.Transform -xslt:$xslt -xml:$xml</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(The transformed XML)</td>
				</tr>
			
				<tr class="input">
					<th>Input</th>
					<td>(An XML string)</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>File.Read xslt-file.xslt => $xslt
Xml.Transform $xslt</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(The transformed XML)</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="FormatNodes"></a>
	<h2>FormatNodes</h2>
	<p>Performs token replacement on each node of a specified XPAth and returns the concatenated result.</p>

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
				<td>xpath</td>
				<td>true</td>
				<td>XPath to return a list of XML nodes.</td>
			</tr>
			
			<tr>
				<td>template</td>
				<td>true</td>
				<td>The template to apply to each node. XPath can be enclosed in brackets. These XPath expessions will be executed on the XML of that node and the resulting content will replace the token.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td><rows>
	<row>
		<name>James</name>
	</row>
	<row>
		<name>Bond</name>
	</row>
</rows></td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Xml.FormatNodes - xpath://row -template:"<p>Name: {name}</p>"</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td><p>Name: James</p><p>Name: Bond</p></td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="CountNodes"></a>
	<h2>CountNodes</h2>
	<p>Returns the number of matching nodes.</p>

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
				<td>xpath</td>
				<td>true</td>
				<td>XPath to return a list of XML nodes.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td><rows>
	<row>
		<name>James</name>
	</row>
	<row>
		<name>Bond</name>
	</row>
</rows></td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Xml.CountNodes -xpath://name</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>2</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

]]>