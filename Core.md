<![CDATA[
<p>For working with the pipeline and its variables.</p>

<ul>
	
	<li><a href="#Clear">Clear</a></li>
	
	<li><a href="#ReadFrom">ReadFrom</a></li>
	
	<li><a href="#WriteTo">WriteTo</a></li>
	
	<li><a href="#SetVar">SetVar</a></li>
	
	<li><a href="#InitVar">InitVar</a></li>
	
	<li><a href="#Now">Now</a></li>
	
	<li><a href="#AppendVar">AppendVar</a></li>
	
	<li><a href="#Label">Label</a></li>
	
	<li><a href="#End">End</a></li>
	
	<li><a href="#DumpToXml">DumpToXml</a></li>
	
</ul>

<hr>


	<a name="Clear"></a>
	<h2>Clear</h2>
	<p>Replaces the input text. (The same as ReplaceAll called with no arguments.)</p>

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
					<td>(Anything)</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Core.Clear</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(Nothing)</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="ReadFrom"></a>
	<h2>ReadFrom</h2>
	<p>Sets the active text to the contents of a variable. Used to retrieve variable values from storage.</p>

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
				<td>var</td>
				<td>true</td>
				<td>The name of the variable to be retrieved.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>(Anything, with the "Name" variable holding the value "James Bond")</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Core.ReadFrom Name</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>James Bond</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="WriteTo"></a>
	<h2>WriteTo</h2>
	<p>Writes the active text to the named variable. Used to push the active text into variable storage.</p>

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
				<td>var</td>
				<td>true</td>
				<td>The name of the variable to which to write the input string.</td>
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
					<td>Core.WriteTo Name</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(The variable "Name" now contains "James Bond".)</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="SetVar"></a>
	<h2>SetVar</h2>
	<p>Sets the value of a variable to the value provided. Does not change the input string.</p>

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
				<td>var</td>
				<td>true</td>
				<td>The name of the variable to set.</td>
			</tr>
			
			<tr>
				<td>value</td>
				<td>false</td>
				<td>The desired value. If not provided, the variable is set to an empty string (same as InitVar).</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>(Anything)</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Core.SetVar -var:Name -value:"James Bond"
ReadFrom Name</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>James Bond</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="InitVar"></a>
	<h2>InitVar</h2>
	<p>Sets the value of a variable to an empty string. The variable can now be referenced without error.</p>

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
				<td>var</td>
				<td>true</td>
				<td>The name of the variable to set. Multiple variables can be specified. All will be initialized.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>(Anything)</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Core.InitVar -var:Name -var:Address -var:City -var:State -var:Zip</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(Unchanged; no output. However, the named variables are all initialized to empty strings.)</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="Now"></a>
	<h2>Now</h2>
	<p>Returns the current date and time, formatted by an optional format string.</p>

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
				<td>format</td>
				<td>false</td>
				<td>The C# time format string with which to format the results.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>(Anything)</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Core.Now -format:"ddd d MMM"</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>Wed 25 Feb</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="AppendVar"></a>
	<h2>AppendVar</h2>
	<p>Appends to the value of a variable in storage.</p>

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
				<td>var</td>
				<td>true</td>
				<td>The name of the variable to which to append data.</td>
			</tr>
			
			<tr>
				<td>value</td>
				<td>false</td>
				<td>The value to append. If omitted, the input string will be appended.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
				<tr class="input">
					<th>Input</th>
					<td>(Anything)</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Core.SetVar -var:Name -value:James
Core.AppendVar -var:Name -value:" Bond"
Core.ReadFrom Name</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>James Bond</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="Label"></a>
	<h2>Label</h2>
	<p>A placeholder filter for a label. Simply passes text through.</p>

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

	<a name="End"></a>
	<h2>End</h2>
	<p>Ends execution.</p>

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
					<td>(Anything)</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Core.End</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(Execution ends, and the active text is passed out of the pipeline as if this was the last command.)</td>
				</tr>
			
		</tbody>
	</table>

	<hr/>

	<a name="DumpToXml"></a>
	<h2>DumpToXml</h2>
	<p>Dumps debug information to output.</p>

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
				<td>io</td>
				<td>false</td>
				<td>Include input and output data (this can get long). Defaults to "true".)</td>
			</tr>
			
			<tr>
				<td>variables</td>
				<td>false</td>
				<td>Include variables (this can get long). Defaults to "true".)</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
		</tbody>
	</table>

	<hr/>

]]>