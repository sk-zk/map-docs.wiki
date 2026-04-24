[[Item ID|Item type IDs]]: 0x26 (38)  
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
Bit 0: Custom roundabout / complex crossroad<br>
Bit 1: Remove semaphores
</p>
</td>
</tr>

<tr><td>
<strong><code>u32 tags_count</code></strong><br>
<strong><code>array_token&nbsp;item_tags</code></strong>
</td><td>
List of tags.
</td></tr>

<tr>
<td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64&nbsp;node_uids</code></strong>
</td>
<td>
<p>UIDs of the nodes of the polygon.</p>
</td>
</tr>

<tr>
<td>
<strong><code>token rule</code></strong>
</td>
<td>
The traffic rule to apply, as defined in <code>/def/world/traffic_rules.sii</code>.
</td>
</tr>

<tr>
<td>
<strong><code>float range</code></strong>
</td>
<td>
If greater than 0, the traffic area is limited to a polyhedron with this height. The polygon formed by the nodes of this item is the bottom face.
</td>
</tr>

</table>