[[Item ID|Item type IDs]]: 0x2D (45)  
Item file: aux

## Structure
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>struct&nbsp;kdop_item</code></strong>
</td><td>
<p>See [[k-DOP item|k‐DOP-item]].</p>

<p>Flags:<br>
none.
</p>
</td></tr>

<tr><td>
<strong><code>u32 tags_count</code></strong><br>
<strong><code>array_token item_tags</code></strong>
</td><td>
Tags.
</td></tr>

<tr><td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64 node_uids</code></strong>
</td><td>
The UIDs of the nodes of this path.
</td></tr>

<tr><td>
<strong><code>u32&nbsp;track_nodes_count</code></strong><br>
<strong><code>array_u64&nbsp;track_node_uids</code></strong>
</td><td>
The UIDs of the track point nodes of this path, if used.
</td></tr>

<tr><td>
<strong><code>u32&nbsp;curve_control_nodes_count</code></strong><br>
<strong><code>array_u64&nbsp;curve_control_node_uids</code></strong>
</td><td>
The UIDs of the curve control nodes of this path. If any of them are not in their default positions, all of them get a separate map node and
are referenced here.
</td></tr>

<tr><td>
<strong><code>u32&nbsp;keyframe_count</code></strong><br>
<strong><code>array_struct&nbsp;keyframe_states</code></strong>
</td><td>

Keyframes of the path; one per node. The keyframe struct looks as follows (<code>edit_save_text</code> does not output the names of its fields):

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>s32</code></strong>
</td><td>
[[Easing function|Keyframe easing function enum]] to use for speed changes.
</p>
</td></tr>

<tr><td>
<strong><code>s32</code></strong>
</td><td>
[[Easing function|Keyframe easing function enum]] to use for rotation changes.
</p>
</td></tr>

<tr><td>
<strong><code>float</code></strong>
</td><td>
Multiplier for the main camera speed.
</p>
</td></tr>

<tr><td>
<strong><code>float</code></strong>
</td><td>
Keyframe FOV.
</p>
</td></tr>

<tr><td>
<strong><code>float3</code></strong>
</td><td>
Position of the first control point.
</p>
</td></tr>

<tr><td>
<strong><code>float3</code></strong>
</td><td>
Position of the second control point.
</p>
</td></tr>
</table>

Unlike what you'd expect, the control point positions stored here are not the positions of the backward and forward control points of node _n_, but rather the forward point of node _n_ and the backward point of node _n_+1.

</td></tr>

<tr><td>
<strong><code>float camera_speed</code></strong><br>
</td><td>
Main camera speed.
</td></tr>

</table>