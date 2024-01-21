A [[prefab slave item|Prefab#u32-slave_count]] which is placed for the `BusStation` spawn point type of a [[prefab]] model.

Item ID: 0x25 (37)  
Item file: base

## Structure
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>struct&nbsp;kdop_item</code></strong>
</td><td>
<p>See [[k-DOP item|k‐DOP-item]].</p>

<p>Flags:<br>
Bit 31: Always 1.
</p>
</td></tr>

<tr><td>
<strong><code>token city_name</code></strong>
</td><td>
The city this is a bus stop for, as defined in <code>/def/city.sii</code>.<br>
The map must contain a [[City]] item with the same token, or the game will log the error "Failed to find city for bus stop".
</td></tr>

<tr><td>
<strong><code>u64 prefab_uid</code></strong>
</td><td>
The UID of the prefab this item is linked to.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
The UID of the node of this item.
</td></tr>

</table>