A plane or series of planes which block map items from being rendered if the plane is between the camera and the item.

[[Item ID|Item type IDs]]: 0x08 (8)  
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
Bit 0: One side only<br> 
Bit 1: Rotated limits<br> 
Byte 2: Start node angle as fixed point sbyte with factor 1/3; must be between -180° and 180°.<br>
Byte 3: End node angle; same as above.<br>
</p>
<tr><td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64 node_uids</code></strong>
</td><td>
<p>UIDs of nodes of this item.</p>
<p>The path of the item is determined only by the order of nodes in this list.</p>
</td></tr>

</table>
