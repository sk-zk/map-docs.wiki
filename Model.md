Item ID: 0x05 (5)  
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
Bit 0: Left hand traffic  <br>
Bit 1: Water reflection  <br>
Bit 2: Ignore cut planes  <br>
Bit 3: No model hookups  <br>
<br>
Bits 4-5: LOD  <br>
&nbsp;&nbsp;&nbsp;&nbsp;0: Dynamic (default)<br>
&nbsp;&nbsp;&nbsp;&nbsp;1: LOD from 100 m<br>
&nbsp;&nbsp;&nbsp;&nbsp;2: LOD from 200 m<br>
<br>
Bit 12: Detail vegetation  <br>
Bit 13: No collision  <br>
Bit 14: No shadows  <br>
Bit 15: No mirror reflection  <br>
Bit 17: Hide terrain
</p>
</td></tr>

<tr><td>
<strong><code>token model</code></strong><br>
</td><td>
Unit name of the model.
</td></tr>

<tr><td>
<strong><code>token model_look</code></strong><br>
<strong><code>token model_variant</code></strong>
</td><td>
Look and variant of the model.
</td></tr>

<tr><td>
<strong><code>u32 add_parts_count</code></strong><br>
<strong><code>array_token add_parts</code></strong>
</td><td>
List of enabled additional parts.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of this item.
</td></tr>

<tr><td>
<strong><code>float scale_x</code></strong><br>
<strong><code>float scale_y</code></strong><br>
<strong><code>float scale_z</code></strong>
</td><td>
Relative scale of the model.
</td></tr>

<tr><td>
<strong><code>token terrain_material</code></strong>
</td><td>
Apparently, there are models with terrain?
</td></tr>

<tr><td>
<strong><code>u32 terrain_color</code></strong>
</td><td>
Color for said terrain as RGBA.
</td></tr>

<tr><td>
<strong><code>float terrain_rot</code></strong>
</td><td>
UV rotation of terrain textures.
</td></tr>

</table>