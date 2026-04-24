Obsolete item.

[[Item ID|Item type IDs]]: 0x0F (15)  
Item file: aux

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
Bit 1: Init hidden<br>
</p>
</td></tr>

<tr><td>
<strong><code>u32 tags_count</code></strong><br>
<strong><code>array_token item_tags</code></strong><br>
</td><td>
A list of tags.
</td></tr>

<tr><td>
<strong><code>token model</code></strong>
</td><td>
Unit name of the model.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of the item.
</td></tr>

</table>