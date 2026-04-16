A prefab slave item which is placed for several spawn point types of a [[prefab]] model.

This item can also be placed by itself, but it will always appear as a gas station trigger regardless of the actual spawn point type set.

Item ID: 0x07 (7)  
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
Byte 0: Spawn point type.<br>
&nbsp;&nbsp;&nbsp;&nbsp;0: Gas station<br>
&nbsp;&nbsp;&nbsp;&nbsp;1: Service station<br>
&nbsp;&nbsp;&nbsp;&nbsp;2: Truck dealer<br>
&nbsp;&nbsp;&nbsp;&nbsp;4: Parking<br>
&nbsp;&nbsp;&nbsp;&nbsp;5: Recruitment agency<br>
&nbsp;&nbsp;&nbsp;&nbsp;7: Weigh station<br>
Bit 31: Always 1.

TODO: Find the other spawn point types
</p>
</td>
</tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
The UID of the node of this item.
</td>
</tr>

<tr><td>
<strong><code>u64&nbsp;prefab_link_uid</code></strong>
</td><td>
The UID of the prefab this item is linked to.
</td>
</tr>

<tr><td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64 node_uids</code></strong>
</td><td>
If this service item represents a truck dealer, this array contains UIDs of nodes which correspond to the trailer spawn points of the prefab descriptor. Otherwise, this array is empty.
</td>
</tr>

</table>