A prefab slave item which is placed for the `GasStation` spawn point type of a [[prefab]] model.

[[Item ID|Item type IDs]]: 0x23 (35)  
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
Bit 31: Always 1.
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
Unused.
</td>
</tr>

</table>