Obsolete item for making pedestrians move along a path.

Walkers have been [deprecated in 1.36](https://modding.scssoft.com/wiki/Games/ETS2/Modding_guides/1.36#Automatic_Walker-%3EMover_Conversion) and replaced with [[Movers|Mover]], but,
despite no longer being used in `europe.mbd`, are still functional as of 1.50.
Adding `sub_mode_types[]: 28` to `editor_data.sii` re-enables the ability to
place Walker items.

[[Item ID|Item type IDs]]: 0x1C (28)  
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
Bit 0: Use curved path (uses a Catmull-Rom spline)<br>
Bit 1: Active during day<br>
Bit 2: Active during night<br>
Bit 3: Bounce at end<br>
Bit 4: Follow dir<br>
Bit 5: Deactivate during nice weather<br>
Bit 6: Deactivate during bad weather<br>
Bit 7: No random speed factor<br>
</p>
</td></tr>

<tr><td>
<strong><code>token name_prefix</code></strong>
</td><td>
</td></tr>

<tr><td>
<strong><code>float speed</code></strong>
</td><td>
</td></tr>

<tr><td>
<strong><code>float end_delay</code></strong>
</td><td>
</td></tr>

<tr><td>
<strong><code>u32 count</code></strong>
</td><td>
</td></tr>

<tr><td>
<strong><code>float width</code></strong>
</td><td>
</td></tr>

<tr><td>
<strong><code>float angle</code></strong>
</td><td>
</td></tr>

<tr><td>
<strong><code>u32 lengths_count</code></strong><br>
<strong><code>array_float lengths</code></strong><br>
</td><td>
Cached lengths of the path segments.
</td></tr>

<tr><td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_float node_uids</code></strong><br>
</td><td>
UIDs of the nodes of the walker.
</td></tr>

</table>