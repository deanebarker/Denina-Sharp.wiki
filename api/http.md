<generated>
<h1>HTTP</h1>
<p>Working with resources over HTTP.</p>

<ul>
	
	<li><a href="#Get">Get</a></li>
	
	<li><a href="#Proxy">Proxy</a></li>
	
</ul>

<hr>


	<a name="Get"></a>
	<h2>Get</h2>
	<p>Makes an HTTP GET request and returns the result.</p>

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
				<td>url</td>
				<td>false</td>
				<td>The URL to request. If not provided, the input string is assumed to be a URL.</td>
			</tr>
			
			<tr>
				<td>encoding</td>
				<td>false</td>
				<td>The parseable encoding for the request. If not specified (or parseable), it defaults to UTF-8.</td>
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
					<td>Http.Get -url:http://denina.org</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(The contents of the page at denina.org)</td>
				</tr>
			
				<tr class="input">
					<th>Input</th>
					<td>http://denina.org</td>
				</tr>
				<tr class="command">
					<th>Command</th>
					<td>Http.Get</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(The contents of the page at denina.org)</td>
				</tr>
			
		</tbody>
	</table>

	<a name="Proxy"></a>
	<h2>Proxy</h2>
	<p>Proxies the current request to a specified URL.</p>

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
				<td>method</td>
				<td>false</td>
				<td>GET or POST. If not provided, the same method is used as the current request.</td>
			</tr>
			
			<tr>
				<td>url</td>
				<td>false</td>
				<td>The URL to request. If not provided, the input string is assumed to be a URL.</td>
			</tr>
			
			<tr>
				<td>get</td>
				<td>false</td>
				<td>GET variables (querystring arguments) to pass-through to the proxy.</td>
			</tr>
			
			<tr>
				<td>post</td>
				<td>false</td>
				<td>POST variables (form arguments) to pass-through to the proxy.</td>
			</tr>
			
			<tr>
				<td>header</td>
				<td>false</td>
				<td>HTTP headers to pass-through to the proxy.</td>
			</tr>
			
			<tr>
				<td>cookie</td>
				<td>false</td>
				<td>Cookies to pass-through to the proxy.</td>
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
					<td>Http.Proxy -url:http://gadgetopia.com/search -get:q -get:p</td>
				</tr>
				<tr class="output">
					<th>Output</th>
					<td>(The results of the page at http://gadgetopia.com/search?q=[whatever]&p=[whatever] as if it were called with the same querystring arguments of "q" and "p" as the request to the current page.)</td>
				</tr>
			
		</tbody>
	</table>

</generated>