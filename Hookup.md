[[Item ID|Item type IDs]]: 0x2F (47)  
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

See [[k-DOP item|k‐DOP-item]].  

Flags:  
Bit 0: Water reflection  
Bit 1: Ignore cut planes  
Bit 2: No shadows  
Bit 3: No mirror reflections  
Bit 5: No physics  
Bit 6: Fixed seed  
Bits 8-9: Node alignment  
&nbsp;&nbsp;&nbsp;&nbsp;0: None  
&nbsp;&nbsp;&nbsp;&nbsp;1: Front  
&nbsp;&nbsp;&nbsp;&nbsp;2: Rear  
Bits 12-13: Spawn probability  
&nbsp;&nbsp;&nbsp;&nbsp;0: Default  
&nbsp;&nbsp;&nbsp;&nbsp;1: 25%  
&nbsp;&nbsp;&nbsp;&nbsp;2: 50%  
&nbsp;&nbsp;&nbsp;&nbsp;3: 75%  
Bits 16-17: Model detail  
&nbsp;&nbsp;&nbsp;&nbsp;0: Default  
&nbsp;&nbsp;&nbsp;&nbsp;1: Average  
&nbsp;&nbsp;&nbsp;&nbsp;2: Low  
&nbsp;&nbsp;&nbsp;&nbsp;3: Very low  

Removed flags:  
Bit 4: Low poly only  
</td></tr>

<tr><td>
<strong><code>string hookup_unit_name</code></strong>
</td><td>
Name of the model pool.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of the item.
</td></tr>

</table>