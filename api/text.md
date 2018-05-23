<![CDATA[
<p>For working with text.</p>

<ul>
	
	<li><a href="#Append">Append</a></li>
	
	<li><a href="#Prepend">Prepend</a></li>
	
	<li><a href="#Concat">Concat</a></li>
	
	<li><a href="#Replace">Replace</a></li>
	
	<li><a href="#ReplaceAll">ReplaceAll</a></li>
	
	<li><a href="#Format">Format</a></li>
	
	<li><a href="#Trim">Trim</a></li>
	
	<li><a href="#FormatLines">FormatLines</a></li>
	
	<li><a href="#ExtractRegex">ExtractRegex</a></li>
	
</ul>

<hr>


	<a name="Append"></a>
	<h2>Append</h2>
	<p>Appends a string to the input string.</p>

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
				<td>suffix</td>
				<td>true</td>
				<td>The string to append to the input string.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>James</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Text.Append -suffix:" Bond"</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>James Bond</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="Prepend"></a>
	<h2>Prepend</h2>
	<p>Prepends a string to the input string.</p>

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
				<td>prefix</td>
				<td>true</td>
				<td>The string to prepend to the input string.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>Bond</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Text.Append -prefix:"James "</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>James Bond</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="Concat"></a>
	<h2>Concat</h2>
	<p>Concatenates a series of arguments together.</p>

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
				<td>value</td>
				<td>true</td>
				<td>Any value (variable or literal). This argument may be repeated multiple times. All passed-in arguments will be concatenated.</td>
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
					<td>Text.Concat -value:James -value:Bond</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>JamesBond</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="Replace"></a>
	<h2>Replace</h2>
	<p>Finds and replaces one string with another.</p>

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
				<td>old</td>
				<td>true</td>
				<td>The string to be replaced.</td>
			</tr>
			
			<tr>
				<td>new</td>
				<td>false</td>
				<td>The new string. If this argument is not provided, String.Empty will be used (so, the Old String will simply be removed.)</td>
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
					<td>Text.Replace -old:James -new:"Bond. James"</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>Bond. James Bond</td>
				</tr>
			
				<tr class="input">
					<th>Input</th>
					<td>James Bond</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Text.Replace -old:"James "</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>Bond</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="ReplaceAll"></a>
	<h2>ReplaceAll</h2>
	<p>Completely replaces the input string.</p>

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
				<td>text</td>
				<td>false</td>
				<td>The new string. After this filter executes, the active text will be set to this value. If no argument is provided, String.Empty is used, effectively clearing the active text.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>(Any)</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>ReplaceAll -text:"James Bond"</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>James Bond</td>
				</tr>
			
				<tr class="input">
					<th>Input</th>
					<td>(Any)</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>ReplaceAll</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(None)</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="Format"></a>
	<h2>Format</h2>
	<p>Performs simple token replacement of variables and the active text.</p>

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
				<td>template</td>
				<td>true</td>
				<td>A format string suitable for usage in String.Format. The input string will replace the {0} token. Variable values will replace {variableName} tokens.</td>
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
					<td>Text.Format -template:"My name is {0}."</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>My name is James Bond.</td>
				</tr>
			
				<tr class="input">
					<th>Input</th>
					<td>(None)</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>SetVar Name "James Bond"
Text.Format "My name is {Name}"</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>My name is James Bond.</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="Trim"></a>
	<h2>Trim</h2>
	<p>Trims whitespace from the ends of the input string.</p>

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
			
		</tbody>
	</table>

	<hr/>

	<a name="FormatLines"></a>
	<h2>FormatLines</h2>
	<p>Performs a template formatting operation on every line in a string and concatenates the result.</p>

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
				<td>template</td>
				<td>true</td>
				<td>A format string suitable for usage in String.Format. Each line will replace the {0} token.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>James Bond
Ernst Blofeld</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Text.FormatLines -template:<li>{0}</li></td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td><li>James Bond</li>
<li>Ernst Blofeld</li></td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="ExtractRegex"></a>
	<h2>ExtractRegex</h2>
	<p>Extracts a substring based on a supplied regex.</p>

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
				<td>pattern</td>
				<td>true</td>
				<td>A regex string pattern. It will require an extraction expression.</td>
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
					<td>Text.ExtractRegex -pattern:a(..)s</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>me</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

]]>