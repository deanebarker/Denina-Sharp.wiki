<generated>
<h1>File</h1>
<p>Working with files on the file system.</p>

<ul>
	
	<li><a href="#Read">Read</a></li>
	
</ul>

<hr>


	<a name="Read"></a>
	<h2>Read</h2>
	<p>Reads the content of a file on the file system.</p>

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
				<td>file</td>
				<td>true</td>
				<td>The path to the file, relative to AppDomain.CurrentDomain.BaseDirectory. This value should not start with a leading slash as Path.Combine will interpret that as "root."</td>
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
					<td>File.Read -file:my-file.txt</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(The contents of my-file.txt, relate to the "File.BaseIncludePath" setting.)</td>
				</tr>
			
		</tbody>
	</table>

</generated>