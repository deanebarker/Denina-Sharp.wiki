<![CDATA[
<p>Creating and manipulating HTML strings.</p>

<ul>
	
	<li><a href="#Extract">Extract</a></li>
	
	<li><a href="#Strip">Strip</a></li>
	
	<li><a href="#Wrap">Wrap</a></li>
	
	<li><a href="#LineBreaks">LineBreaks</a></li>
	
	<li><a href="#MakeTag">MakeTag</a></li>
	
	<li><a href="#SetAttribute">SetAttribute</a></li>
	
</ul>

<hr>


	<a name="Extract"></a>
	<h2>Extract</h2>
	<p>Extracts an element from an HTML string.</p>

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
				<td>The AngleSharp selector (very CSS like).</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td><html>
    <body>
        <div id="a">James Bond</div>
    </body>
</html></td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Html.Extract -path:div#a</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>James Bond</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="Strip"></a>
	<h2>Strip</h2>
	<p>Strips tags from the HTML string.)</p>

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

			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>James <b>Bond</b>.</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Html.StripTags</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>James Bond.</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="Wrap"></a>
	<h2>Wrap</h2>
	<p>Wraps the input string in a specified HTML tag with optional class and/or ID.</p>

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
				<td>tag</td>
				<td>true</td>
				<td>The name of the HTML tag in which to wrap the content.</td>
			</tr>
			
			<tr>
				<td>class</td>
				<td>false</td>
				<td>If provided, the tag will use this as a "class" attribute.</td>
			</tr>
			
			<tr>
				<td>id</td>
				<td>false</td>
				<td>If provided, the tag will use this as an "id" attribute.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>James Bond</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Html.Wrap -tag:div -class:spy -id:agent</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td><div id="spy" class="agent">James Bond</div></td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="LineBreaks"></a>
	<h2>LineBreaks</h2>
	<p>Replaces line breaks with the corresponding HTML tag.</p>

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

			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>James
Bond</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Html.LineBreaks</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>James<br/>Bond</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="MakeTag"></a>
	<h2>MakeTag</h2>
	<p>Creates an arbitrary HTML tag from supplied data.</p>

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
				<td>tag</td>
				<td>true</td>
				<td>The name of the tag.</td>
			</tr>
			
			<tr>
				<td>content</td>
				<td>false</td>
				<td>The content of the tag. If not supplied, the input text will be used.</td>
			</tr>
			
			<tr>
				<td>*</td>
				<td>false</td>
				<td>All arguments other than "tag" and "content" will be converted to HTML attributes of the same name and value.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>(None)</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Html.MakeTag -tag:div -content:"James Bond" -data-number:007</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td><div data-number="007">James Bond</div></td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="SetAttribute"></a>
	<h2>SetAttribute</h2>
	<p>Set a specific attribute on a tag.</p>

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
				<td>The path to the tag.</td>
			</tr>
			
			<tr>
				<td>attribute</td>
				<td>true</td>
				<td>The name of the attribute to set.</td>
			</tr>
			
			<tr>
				<td>val</td>
				<td>true</td>
				<td>The new value of the attribute.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td><div data-number="006">James Bond</div></td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Html.SetAttribute -path:div -attribute:data-number -value:007</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td><div data-number="007">James Bond</div></td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

]]>