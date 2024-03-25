# Organization #
<table>
<tr>
<td colspan="2" width='50%' valign='top'>
<h2>Aggregates</h2>
Aggregate functions are performed across a collection of rows.
Aggregate extensions show up in the Aggregate Builder and behave like the built-in BIRT Aggregates (e.g. Count, Sum...)
Custom aggregates support all of the grouping and filtering options that the standard aggregates support.<br>


The birt-aggregations-lib project adds a set of aggregations to use in place of the built-in aggregations to avoid the tiny errors that can be produced by floating-point calculations.
<br/>
</tr><tr>
<td width='50%' valign='top'>
<table>
	<tr>
		<th>Built-In Aggregate</th>
		<th>Corresponding Decimal Aggregate</th>
	</tr>
	<tr>
		<td>AVE</td>
		<td>Decimal Average</td>
	</tr>
	<tr>
		<td>FIRST</td>
		<td>Decimal First</td>
	</tr>
	<tr>
		<td>LAST</td>
		<td>Decimal Last</td>
	</tr>
	<tr>
		<td>MAX</td>
		<td>Decimal Max</td>
	</tr>
	<tr>
		<td>MEDIAN</td>
		<td>Decimal Median</td>
	<tr>
		<td>MIN</td>
		<td>Decimal Min</td>
	</tr>
	<tr>
		<td>MODE</td>
		<td>Decimal Mode</td>
	</tr>
	<tr>
		<td>MOVINGAVE</td>
		<td>Decimal Moving Ave</td>
	</tr>
	<tr>
		<td>NPV</td>
		<td>Decimal NPV</td>
	</tr>
	<tr>
		<td>PERCENTILE</td>
		<td>Decimal Percentile</td>
	</tr>
	<tr>
		<td>PERCENTSUM</td>
		<td>Decimal Percent Sum</td>
	</tr>
	<tr>
		<td>QUARTILE</td>
		<td>Decimal Quartile</td>
	</tr>
	<tr>
		<td>RANGE</td>
		<td>Decimal Range</td>
	</tr>
	<tr>
		<td>RUNNINGNPV</td>
		<td>Decimal Running NPV</td>
	</tr>
	<tr>
		<td>RUNNINGSUM</td>
		<td>Decimal Running Sum</td>
	</tr>
	<tr>
		<td>STDDEV</td>
		<td>Decimal StdDev</td>
	</tr>
	<tr>
		<td>SUM</td>
		<td>Decimal Sum</td>
	</tr>
	<tr>
		<td>VARIANCE</td>
		<td>Decimal Variance</td>
	</tr>
	<tr>
		<td>WEIGHTEDAVE</td>
		<td>Decimal Weighted Ave</td>
	</tr>
</table>
<br/><br/>


</td>
<td width='50%'><img src='http://innoventsolutions.github.io/images/birt-functions-lib/AggregationBuilder.png' /></td>
</tr>
</table>


