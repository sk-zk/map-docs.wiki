[[Item ID|Item type IDs]]: 0x09 (9)  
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
Bit 0: Use curved path (uses a Catmull-Rom spline) <br>
Bit 1: Active during day  <br>
Bit 2: Active during night  <br>
Bit 3: Bounce at end  <br>
Bit 4: Follow dir  <br>
Bit 5: Water reflection  <br>
Bit 6: Ignore cut planes  <br>
Bit 9: Don't use sound  <br>
Bit 10: Active during nice weather  <br>
Bit 11: Active during bad weather  <br>
Bit 12: Prefer nonmovable animation  <br>
Bit 13: Uniform item placement  <br>
Bit 14: Keep orientation on bounce  <br>
<br>
Removed flags:  <br>
Bit 7: Ignore bounding volume  <br>
Bit 8: Pedestrian
</p>
</td></tr>

<tr><td>
<strong><code>u32 tags_count</code></strong><br>
<strong><code>array_token item_tags</code></strong>
</td><td>
List of tags.
</td></tr>

<tr><td>
<strong><code>token mover_model</code></strong><br>
</td><td>
Unit name of the model, as defined in <code>/def/world/mover.sii</code>.
</td></tr>

<tr><td>
<strong><code>token look</code></strong><br>
<strong><code>token variant</code></strong>
</td><td>
Look and variant of the model.
</td></tr>

<tr><td>
<strong><code>float speed</code></strong>
</td><td>
Speed of the objects. Not sure about the unit.
</td></tr>

<tr><td>
<strong><code>float end_delay</code></strong>
</td><td>
Sets for how long objects pause at the end of the path, in seconds.
</td></tr>

<tr><td>
<strong><code>float width</code></strong>
</td><td>
The width of the path.
</td></tr>

<tr><td>
<strong><code>u32 count</code></strong>
</td><td>
Amount of objects on the path.
</td></tr>

<tr><td>
<strong><code>u32 lengths_count</code></strong><br>
<strong><code>array_float lengths</code></strong>
</td><td>
<p>Cached lengths of each individual segment.</p>
</td></tr>

<tr><td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64 node_uids</code></strong>
</td><td>
<p>The UIDs of the mover's nodes.</p>
<p>The path of the item is determined only by the order of nodes in this list.</p>
</td></tr>

<table>
