[[Item ID|Item type IDs]]: 0x12 (18)  
Item file: base

## Structure
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr>
<td>
<strong><code>struct kdop_item</code></strong>
</td>
<td>
<p>See [[k-DOP item|k‐DOP-item]].</p>
<p>Flags:<br>
Byte 0: Overlay type.<br>
&nbsp;&nbsp;&nbsp;&nbsp;0: Road name: item will display an image<br>
&nbsp;&nbsp;&nbsp;&nbsp;1: Parking: item will display a rest area symbol<br>
&nbsp;&nbsp;&nbsp;&nbsp;2: City name: item will display the name of a city like a City item<br>
&nbsp;&nbsp;&nbsp;&nbsp;3: User text: item will display user text<br>
&nbsp;&nbsp;&nbsp;&nbsp;4: Landmark: (?)<br>
Byte 1: [[DLC guard]]<br>
Bit 16: Secret overlay<br>
Bits 17-24:  Hide for zoom levels 0-7 respectively<br>
</p>
</td>
</tr>

<tr>
<td>
<strong><code>token look_name</code></strong><br>
</td>
<td>
The road name image / city name to use.
</td>
</tr>


<tr>
<td>
<strong><code>u64 node_uid</code></strong>
</td>
<td>
The UID of the node of this item.
</td>
</tr>

</table>