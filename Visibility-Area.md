Defines a rectangular area in which, if the camera is inside it, child items are rendered differently.

[[Item ID|Item type IDs]]: 0x30 (48)  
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

See [[k-DOP item|k‐DOP-item]].  

Flags:  
Bits 0-1: Area behavior.  
&nbsp;&nbsp;&nbsp;&nbsp;0: "Show hidden objects" (ignores cut planes for child objects)  
&nbsp;&nbsp;&nbsp;&nbsp;1: "Hide objects" (child objects are invisible inside the area)  
&nbsp;&nbsp;&nbsp;&nbsp;2: "Show objects" (child objects are only visible inside the area)  
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of the item.
</td></tr>

<tr><td>
<strong><code>float half_size_x</code><br>
<code>float half_size_y</code></strong>
</td><td>
Width (X axis) and height (Z axis) of the area in meters, divided by 2. 
</td></tr>

<tr><td>
<strong><code>u32 children_count</code><br>
<code>u64 child_uid</code> (repeated)</strong>
</td><td>
UIDs of the child objects of this area. Can reference both base items and aux items.
</td></tr>

</table>