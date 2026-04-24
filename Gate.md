[[Item ID|Item type IDs]]: 0x31 (49)  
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
Bits 0-1: Gate type.<br>
&nbsp;&nbsp;&nbsp;&nbsp;0: Activated by trigger(s)<br>
&nbsp;&nbsp;&nbsp;&nbsp;1: Always open<br>
&nbsp;&nbsp;&nbsp;&nbsp;2: Always closed<br>
</p>
</td></tr>

<tr><td>
<strong><code>token&nbsp;gate_model_unit_name</code></strong>
</td><td>
Unit name of the model, as defined in <code>/def/world/gate_model.sii</code>.
</td></tr>

<tr><td>
<strong><code>u32 node_count</code><br><code>array_u64 node_uids</code></strong>
</td><td>
UID of the node of this item, followed by the UID(s) of the node(s) of the triggers if the item is activated by triggers.
</td></tr>

<tr><td>
<strong><code>struct&nbsp;activation_point_unit</code></strong>
</td><td>

Up to two trigger points. There are always two of these structs in the file, regardless of how many are used.

<table>
<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>string&nbsp;trigger_unit_name</code></strong>
</td><td>
Full unit name of the trigger.<br>
Set to an empty string if unused.
</td></tr>

<tr><td>
<strong><code>s32 trigger_node_idx</code></strong>
</td><td>
The UID of the node of the trigger,<br>as an index for the <code>node_uids</code> array above.<br>
Set to -1 if unused.
</td></tr>

</table>
</td></tr>


</table>
