Item ID: 0x0C (12)  
Item file: base

## Structure
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>struct kdop_item</code></strong>
</td><td>
<p>See [[k-DOP item|k‐DOP-item]].</p>

<p>Flags:<br>
Bit 0: Don't show in UI map<br>
Bit 1: Don't trigger visit<br>
</p>
</td></tr>

<tr><td>
<strong><code>token city</code></strong>
</td><td>
Unit name of the city, as defined in <code>/def/city.sii</code>.
</td></tr>

<tr><td>
<strong><code>float width</code></strong><br>
<strong><code>float height</code></strong>
</td><td>
Width and height of the area in meters.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of this item.
</td></tr>

</table>