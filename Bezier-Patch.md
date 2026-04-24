Generates terrain from a Bézier surface with 4×4 control points.

[[Item ID|Item type IDs]]: 0x27 (39)  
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
Bit 0: Ignore cut planes<br>
Bit 1: Water reflection<br>
Bits 2-3: Noise power<br>
&nbsp;&nbsp;&nbsp;&nbsp;0: 100%<br>
&nbsp;&nbsp;&nbsp;&nbsp;1: 50%<br>
&nbsp;&nbsp;&nbsp;&nbsp;2: 0%<br>
Bit 4: No detail vegetation<br>
Bit 5: Low poly vegetation<br>
Bit 6: No collision<br>
Bit 7: No terrain shadows<br>
Bit 8: Inner vegetation sphere space<br>
Bit 9: Smooth detail vegetation<br>
Bit 10: No vegetation collision
</p>
</td></tr>

<tr><td>
<strong><code>float3 control_point</code> ×16</strong>
</td><td>
The positions of the 4×4 control points of the item, relative to its center.
</td></tr>

<tr><td>
<strong><code>u16 x_tess</code></strong><br>
<strong><code>u16 z_tess</code></strong>
</td><td>
Amount of terrain quad columns and rows of the generated terrain (minus one, so setting it to 4, for example, will generate 5).<br>
The maximum value is 250.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of this item.
</td></tr>

<tr><td>
<strong><code>u32 rnd_seed</code></strong>
</td><td>
The seed for the RNG which determines which vegetation models
to place. The positions of the models are not affected by this.
</td></tr>

<tr><td>
<strong><code>struct vegetation</code> ×3</strong>
</td><td>
Vegetation, see [[Vegetation struct]].
</td></tr>

<tr><td>
<strong><code>u32 veg_sphere_count</code></strong><br>
<strong><code>array_struct&nbsp;veg_spheres</code></strong>
</td><td>
List of vegetation spheres. See [[Vegetation sphere struct]].
</td></tr>

<tr><td>
<strong><code>struct quad_info</code></strong>
</td><td>
Terrain data; see [[Quad info struct]].<br>
<code>size_x</code> and <code>size_y</code> correspond to <code>x_tess</code> + 1 and <code>z_tess</code> + 1.
</td></tr>


</table>
