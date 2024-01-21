Item ID: 0x2A (42)  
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
Bit 0:  Draw over<br>
Bit 1:  Draw outline  <br>
Bit 3:  Type of map area:<br> 
&nbsp;&nbsp;&nbsp;&nbsp;0: Visual for color tiles in the minimap  <br>
&nbsp;&nbsp;&nbsp;&nbsp;1: Navigation for marking entrance of big rest areas etc.<br>  
Bit 4: Secret area<br>
Byte 1: [[DLC guard]]
</p>
</td>
</tr>

<tr>
<td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64 node_uids</code></strong>
</td>
<td>
<p>UIDs of the nodes of the polygon.</p>
</td>
</tr>


<tr>
<td>
<strong><code>u32 color</code></strong>
</td>
<td>
Color of highlighted area in GPS navigation and UI map.<br>
&nbsp;&nbsp;&nbsp;&nbsp;0: Road<br>
&nbsp;&nbsp;&nbsp;&nbsp;1: Light<br>
&nbsp;&nbsp;&nbsp;&nbsp;2: Dark<br>
&nbsp;&nbsp;&nbsp;&nbsp;3: Green
</td>
</tr>

</table>