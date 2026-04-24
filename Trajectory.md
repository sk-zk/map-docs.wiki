[[Item ID|Item type IDs]]: 0x29 (41)  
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
Bit 0: Force this way<br>
Bit 1: Low probability<br>
Bit 3: Limit displacement<br>
Bits 4-7: Blinker type<br>
&nbsp;&nbsp;&nbsp;&nbsp;0: No blinker<br>
&nbsp;&nbsp;&nbsp;&nbsp;1: No blinker forced<br>
&nbsp;&nbsp;&nbsp;&nbsp;2: Right blinker<br>
&nbsp;&nbsp;&nbsp;&nbsp;4: Left blinker<br>
Bits 8-11: Priority modifier; 0 means none<br>
Bit 12: Public<br>
Bit 13: Parking spot<br>
Bit 14: One way bonus<br>
Bit 15: Spawning<br>
Bit 16: Ignore cut planes<br>

</p>
</td></tr>

<tr><td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64 node_uids</code></strong><br>
</td><td>
UIDs of the nodes of this item.
</td></tr>

<tr><td>
<strong><code>token access_rule</code></strong>
</td><td>
</td></tr>

<tr><td>
<strong><code>u32 rules_count</code></strong><br>
<strong><code>array_struct rules</code></strong><br>
</td><td>
See [[Trajectory rule struct]].
</td></tr>

<tr><td>
<strong><code>u32 checkpoints_count</code></strong><br>
<strong><code>array_struct checkpoints</code></strong><br>
</td><td>
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>token checkpoint_item_route</code></strong>
</td><td>
</td></tr>

<tr><td>
<strong><code>token checkpoint_item_token</code></strong>
</td><td>
</td></tr>

</table>
</td></tr>

<tr><td>
<strong><code>u32 tags_count</code></strong><br>
<strong><code>array_struct item_tags</code></strong><br>
</td><td>
Tags.
</td></tr>

</table>