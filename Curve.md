[[Item ID|Item type IDs]]: 0x2C (44)  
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
Bit 2: No collision<br>
Bit 6: No shadows<br>
Bit 7: No mirror reflection<br>
Bits 16-19: Color variant, 1-indexed. 0 means the scheme doesn't have any. (Oddly, this index is shared across all subcurves.)<br>
Bit 20: Low detail<br>
Bit 21: Use linear path<br>
Bit 22: Detail vegetation
</p>
</td></tr>

<tr><td>
<strong><code>array_u64 node_uids</code></strong>
</td><td>
Contains four elements: the UIDs of the backward node and the forward node,
followed by helper nodes (if used; set to 0 otherwise): some variants of
some curves define model locators for which the editor adds nodes to the map,
which other polyline items can be attached to.
</td></tr>

<tr><td>
<strong><code>float length</code></strong>
</td><td>
Cached length of the item. The maximum length of a curve item is 1000 m.
</td></tr>

<tr><td>
<strong><code>u32&nbsp;subcurve_use_mask</code></strong>
</td><td>
<p>A bitmask defining which of the item's four subcurve slots are in use. For example, if this value is set to 0b0011, it means that the <code>subcurves</code> array will contain two items which occupy slots A (1) and B (2).</p>
<p>Slot A must not be empty. The other three can be assigned freely, and holes are allowed.</p>
</td></tr>

<tr><td>
<strong><code>array_struct&nbsp;subcurves</code></strong>
</td><td>
One to four subcurves; see [[Subcurve struct]].
</td></tr>

</table>
