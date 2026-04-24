A ferry port activator.

[[Item ID|Item type IDs]]: 0x13 (19)  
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
Bit 0: Train transport<br>
Bit 1: Cutscene</p>
</td></tr>

<tr><td>
<strong><code>token ferry_name</code></strong>
</td><td>
Unit name of the ferry port, as defined in <code>/def/ferry.sii</code>.
</td></tr>

<tr><td>
<strong><code>u64 prefab_link_uid</code></strong>
</td><td>
<p>UID of the [[prefab]] this ferry is linked to.</p>
<p>As far as I understand it, the editor links a prefab when the ferry item is inside the prefab and the prefab has the ferry entrance flag enabled.</p>
<p>Set to 0 if unlinked.</p>
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of this item.
</td></tr>

<tr><td>
<strong><code>float3&nbsp;unload_offset</code></strong>
</td><td>
Modifies where the player spawns when arriving here, I guess?
</td></tr>

</table>
