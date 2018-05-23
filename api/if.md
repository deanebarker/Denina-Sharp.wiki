<![CDATA[
<p>For handling conditional execution.</p>

<ul>
	
	<li><a href="#NoVar">NoVar</a></li>
	
	<li><a href="#IsEmpty">IsEmpty</a></li>
	
	<li><a href="#IsEqualTo">IsEqualTo</a></li>
	
	<li><a href="#IsInGroup">IsInGroup</a></li>
	
	<li><a href="#IsNotInGroup">IsNotInGroup</a></li>
	
</ul>

<hr>


	<a name="NoVar"></a>
	<h2>NoVar</h2>
	<p>Goes to the specified label if the specified variable has not been initialized.</p>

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
				<td>The variable to check for a value.</td>
			</tr>
			
			<tr>
				<td>label</td>
				<td>true</td>
				<td>The label to find if the specified variable has no value.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
		</tbody>
	</table>

	<hr/>

	<a name="IsEmpty"></a>
	<h2>IsEmpty</h2>
	<p>Goes to the specified label if the input text is empty.</p>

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
				<td>label</td>
				<td>true</td>
				<td>The label to find if the input text is empty.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
		</tbody>
	</table>

	<hr/>

	<a name="IsEqualTo"></a>
	<h2>IsEqualTo</h2>
	<p>Goes to the specified label if the input text is equal.</p>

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
				<td>label</td>
				<td>true</td>
				<td>The label to find if the input text is empty.</td>
			</tr>
			
			<tr>
				<td>value</td>
				<td>true</td>
				<td>The value to check against.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
		</tbody>
	</table>

	<hr/>

	<a name="IsInGroup"></a>
	<h2>IsInGroup</h2>
	<p>Goes to the specified label if current user is in the specified group.</p>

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
				<td>group</td>
				<td>true</td>
				<td>The group to check.</td>
			</tr>
			
			<tr>
				<td>label</td>
				<td>true</td>
				<td>The label to go to if the check is true.</td>
			</tr>
			
		</tbody>
	</table>


	<h3>Samples</h3>
		<table class="denina-samples table">
			<tbody>
			
		</tbody>
	</table>

	<hr/>

	<a name="IsNotInGroup"></a>
	<h2>IsNotInGroup</h2>
	<p>Goes to the specified label if current user is in the specified group.</p>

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
				<td>group</td>
				<td>true</td>
				<td>The group to check.</td>
			</tr>
			
			<tr>
				<td>label</td>
				<td>true</td>
				<td>The label to go to if the check is true.</td>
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