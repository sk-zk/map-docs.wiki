Item ID: 0x22 (34)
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
<strong><code>array_token item_tags</code></strong>
</td><td>
List of tags.
</td></tr>

<tr><td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64 node_uid</code></strong>
</td><td>
UIDs of the nodes of this item.
</td></tr>

<tr><td>
<strong><code>u32 action_count</code></strong><br>
<strong><code>array_struct actions</code></strong>
</td><td>
The action(s) this trigger will start.
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>token name</code></strong>
</td><td>
Unit name of the trigger action, as defined in <code>/def/world/trigger_action.sii</code>.
</td></tr>

<tr><td>
<strong><code>struct custom_params</code></strong>
</td><td>
See [[Action Parameters Struct]].
</td></tr>

</table>

</td></tr>

</table>