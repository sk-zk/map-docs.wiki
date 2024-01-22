The .base, .aux and .snd files contain the items and nodes of a sector. The structure of all three files is identical; the only difference is which item types they contain.

<p><strong>.base</strong> contains the following item types:<br>
[[Bus Stop]], [[City]], [[Company]], [[Cut Plane]], [[Cutscene]], [[Ferry]], [[Fuel Pump]], [[Garage]], [[Map Area]], 
[[Map Overlay]], [[Prefab]], [[Road]], [[Service]], [[Sign]] (if it has a traffic rule), 
[[Traffic Area]], [[Trajectory]], [[Trigger]], [[Visibility Area]].</p>

<p><strong>.aux</strong> contains the following item types:<br>
[[Animated Model]], [[Bezier Patch]], [[Buildings]], [[Camera Path]], [[Camera Point]], [[Compound]], [[Curve]], 
[[Far Model]], [[Gate]], [[Hinge]], [[Hookup]], [[Model]], [[Mover]], [[No Weather Area]],
[[Sign]] (if it doesn't have a traffic rule), [[Terrain]], [[Walker]].</p>

<p><strong>.snd</strong> contains the following item types:<br>
[[Sound]]</p>

The .snd file is optional. The other two must be present even if one of them contains no items.

## Structure

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong>Header</strong>
</td><td>
See [[Header]].
</td></tr>

<tr><td>
<strong><code>u32 item_count</code></strong><br>
<strong><code>array_struct&nbsp;items</code></strong>
</td><td>
Contains the items of the sector. Each entry starts with a [[k-DOP item|k‐DOP-item]] followed by item-specific data.
</td></tr>

<tr><td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_struct&nbsp;nodes</code></strong>
</td><td>
Contains the [[nodes|Node]] of the items in this file.
</td></tr>

<tr><td>
<strong><code>u32&nbsp;vis_area_child_count</code></strong><br>
<strong><code>array_u64 uids</code></strong>
</td><td>
<p>If there are any items in the file which are parented by a [[visibility area]], and that area is set to "Show objects" (items are only rendered if the camera is inside the area), those items' UIDs are cached here.</p>
<p>The UID reference is written to the sector of the items, not the area.</p>
<p>Each item's UID will only be written once, even if it is parented by multiple areas.</p>
</td></tr>

</table>