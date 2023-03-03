A container type which groups multiple aux items into a single item and gives them an additional group node which acts as the parent.

The editor only allows items of the same type to be compounded. I've yet to check what happens if a compound with multiple item types is loaded.

The nodes of the compounded items are also contained within this compound item rather than the regular node array at the end of the file.

Item ID: 0x28 (40)  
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
<p>See [[kDOP item]].</p>
<p>Flags:<br>
Bit 0: Water reflection<br>
Bit 1: Ignore cut planes<br>
Bit 4: No collision<br>
Bit 5: No shadows<br>
Bit 6: No mirror reflection
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the compound node.
</td></tr>

<tr><td>
<strong><code>u32 child_count</code></strong><br>
<strong><code>array_struct children</code></strong>
</td><td>
Contains the items.
</td></tr>

<tr><td>
<strong><code>u32 child_node_count</code></strong><br>
<strong><code>array_struct child_nodes</code></strong>
</td><td>
Contains the nodes of the items.
</td></tr>

</table>