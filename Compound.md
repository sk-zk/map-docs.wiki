A compound is a container type which groups multiple .aux items into a single item, with an additional parent node to which they are tethered. Both the item data and the nodes of compounded items are contained within its compound item rather than having entries in the regular item and node arrays of the sector file.

The editor does not allow signs to be added to compounds, but signs without traffic rules can be added externally and the game will load them without issues.  
Likewise, the editor requires a compound to consist of at least two items, but a compound of only one item, though somewhat pointless, is supported if created externally.  
An equally pointless empty compound can be created by adding `sub_mode_types[]: 40` to `editor_data.sii` and selecting Compound Model from the item type menu.

A compound which contains a .base item will crash the game.

[[Item ID|Item type IDs]]: 0x28 (40)  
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
Bit 0: Water reflection<br>
Bit 1: Ignore cut planes<br>
Bit 4: No collision<br>
Bit 5: No shadows<br>
Bit 6: No mirror reflection
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the compound's parent node.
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