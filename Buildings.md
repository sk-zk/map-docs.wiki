[[Item ID|Item type IDs]]: 0x02 (2)  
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
Bit 0: No accessories<br>  
Bit 1: Water reflection<br> 
Bit 2: Ignore cut planes<br>  
Bit 3: No collision<br>  
Bit 4: No shadows<br>  
Bit 5: No mirror reflection<br>  
Byte 1: [[DLC guard]]<br> 
Byte 2: Color variant, 1-indexed. 0 means the scheme doesn't have any<br>  
</td></tr>

<tr><td>
<strong><code>token scheme</code></strong>
</td><td>
Unit name of the building scheme, as defined in as defined in <code>/def/world/building_scheme.sii</code>.
</td></tr>

<tr><td>
<strong><code>token look_override</code></strong>
</td><td>
The look of the building model.
</td></tr>

<tr><td>
<strong><code>array_u64 node_uids</code></strong>
</td><td>
UIDs of the backward and forward node.
</td></tr>

<tr><td>
<strong><code>float length</code></strong>
</td><td>
Cached length of this item; see [[Polyline item]].
</td></tr>

<tr><td>
<strong><code>u32 random_seed</code></strong>
</td><td>
The seed for the RNG which determines which vegetation models
to place. The position of the models does not appear to be
affected by this.
</td></tr>

<tr><td>
<strong><code>float stretch_coef</code></strong>
</td><td>
Stretches the scheme along the path. For some buildings, this stretches the model; for others, it places the elements further apart. Defaults to 1.
</td></tr>

<tr><td>
<strong><code>u32&nbsp;building_height_offset_count</code></strong><br>
<strong><code>array_float&nbsp;building_height_offsets</code></strong>
</td><td>
<p>Defines offsets for individual elements of the building.</p>
<p>Offsets are applied to elements in order. For instance, if you want the third element to have an offset of 5, the content of the array should be [0, 0, 5].</p>
<p>The editor uses this for the "Snap to ground" tool.</p>
</td></tr>

</table>
