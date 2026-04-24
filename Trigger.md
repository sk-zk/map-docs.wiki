[[Item ID|Item type IDs]]: 0x22 (34)  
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
Bit 0: Partial activation<br>
Bit 1: Oriented activation<br>
Bit 2: Vehicle activator<br>
Bit 3: Connected trailer activator<br>
Bit 4: Disconnected trailer activator<br>
Bit 5: Collision activation<br>
Byte 1: [[DLC guard]]<br>
Bit 16: Init disabled<br>
Bit 17: Far view distance<br>
Bit 18: Secret trigger<br>
</td></tr>

<tr><td>
<strong><code>u32 tags_count</code></strong><br>
<strong><code>array_token&nbsp;item_tags</code></strong>
</td><td>
List of tags.
</td></tr>

<tr><td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64&nbsp;node_uid</code></strong>
</td><td>
<p>UIDs of the nodes of this item.</p>
<p>If there are two nodes, the trigger area is a cylinder, with the first node defining its center and the second node defining one point on its circumference.<br>
If there is only one node, this item is a legacy version of the former with an additional range parameter at the end.<br>
Otherwise, the nodes define the circumference of a prism.</p>
<p>The rotation of nodes is ignored; its y coordinates influence the height of the trigger area.</p>
</td></tr>

<tr><td>
<strong><code>u32 action_count</code></strong><br>
<strong><code>array_struct actions</code></strong>
</td><td>
The trigger action(s) this trigger will start; see [[Action Struct]].
</td></tr>

<tr><td>
<strong><code>float trigger_range</code></strong>
</td><td>
Radius of legacy triggers; only present if this item has only one node.
</td></tr>

</table>