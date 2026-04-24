A prefab slave item which is placed for the `GaragePoint` and `BuyPoint` spawn point types of a [[prefab]] model.

[[Item ID|Item type IDs]]: 0x16 (22)  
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
<strong><code>token city_name</code></strong>
</td><td>
The city this is a garage for, as defined in <code>/def/city.sii</code>.<br>
The map must contain a [[City]] item with the same token, or the game will log the error "Failed to find city for garage".
</td>
</tr>

<tr><td>
<strong><code>u32 buy_mode</code></strong>
</td><td>
Determines if the point is a <code>BuyPoint</code> (1) or <code>GaragePoint</code> (0).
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
<p>UIDs of nodes placed for the <code>TrailerSpawn</code> spawn point.</p>
</td>
</tr>

</table>