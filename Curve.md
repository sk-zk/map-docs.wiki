Item ID: 0x2C (44)  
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
Bit 1: Ignore cut planes  <br>
Bit 2: No collision  <br>
Bit 3: Invert geometry  <br>
Bit 4: Stepped geometry  <br>
Bit 5: Perlin noise  <br>
Bit 6: No shadows  <br>
Bit 7: No mirror reflection  <br>
Bits 16-19: Color variant, 1-indexed. 0 means the curve doesn't have any<br>
Bit 20: Low poly vegetation  <br>
Bit 21: Use linear path  <br>
Bit 22: Detail vegetation
</p>
</td></tr>

<tr><td>
<strong><code>token model</code></strong>
</td><td>
Unit name of the curve model, as defined in <code>/def/world/curve_model.sii</code>.

[Here's the official documentation](https://modding.scssoft.com/wiki/Games/ETS2/Modding_guides/1.35#Curve_items) for curve units.
</td></tr>

<tr><td>
<strong><code>array_u64 node_uids</code></strong>
</td><td>
Contains four elements: the UIDs of the backward node and the forward node,
followed by helper nodes (if used; set to 0 otherwise). Some variants of
some curves define model  locators for which the editor adds nodes to the map,
which other polyline items can be attached to.
</td></tr>

<tr><td>
<strong><code>float length</code></strong>
</td><td>
Cached length of the segment. The maximum length of a curve segment is 1000 m.
</td></tr>

<tr><td>
<strong><code>u32 random_seed</code></strong>
</td><td>
Seed for vegetation etc.
</td></tr>

<tr><td>
<strong><code>float stretch_coef</code></strong>
</td><td>
Coefficient for stretching the scheme along the path. For some curves,
this stretches the model; for others, it places its elements further apart.
</td></tr>

<tr><td>
<strong><code>float scale</code></strong>
</td><td>
Scale of the model. Does not affect vegetation models.
</td></tr>

<tr><td>
<strong><code>float fixed_step</code></strong>
</td><td>
If not 0, forces the model to repeat every <i>n</i> meters, overriding the default.
</td></tr>

<tr><td>
<strong><code>token terrain_material</code></strong>
</td><td>
Unit name of the terrain material for models like <code>terrain_decal_*m</code>.
</td></tr>

<tr><td>
<strong><code>u32 terrain_color</code></strong>
</td><td>
Color tint of the terrain as RGBA. Default is #FFFFFFFF (white).
</td></tr>

<tr><td>
<strong><code>float terrain_rot</code></strong>
</td><td>
UV rotation of the terrain texture.
</td></tr>

<tr><td>
<strong><code>token first_part</code></strong><br>
<strong><code>token last_part</code></strong><br>
<strong><code>token&nbsp;center_part_variation</code></strong>
</td><td>
Unit names of the first part, last part and center part.
</td></tr>

<tr><td>
<strong><code>token model_look</code></strong>
</td><td>
Look of the curve model, if applicable.
</td></tr>

<tr><td>
<strong><code>u32 height_offset_count</code></strong><br>
<strong><code>array_float&nbsp;height_offsets</code></strong>
</td><td>
Defines offsets for individual elements of the building.

Offsets are applied to elements in order. For instance, if you want the third element to have an offset of 5, the content of the array should be [0, 0, 5].

The editor uses this for the "Snap to ground" tool.
</td></tr>

</table>
