A rectangular cuboid which marks the enclosed area as belonging to a specific city.

The size along the X and Z axes is defined by the `width` and `height` properties; the size along the Y axis is fixed at 700 meters. The X and Z coordinates of the item's node set the center of the cuboid; the Y coordinate sets the position of the top face. The cuboid may be rotated along the Y axis (yaw), but not the other two.

Item ID: 0x0C (12)  
Item file: base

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
Bit 0: Don't show in UI map<br>
Bit 1: Don't trigger visit<br>
</p>
</td></tr>

<tr><td>
<strong><code>token city</code></strong>
</td><td>
Unit name of the city, as defined in <code>/def/city.sii</code>.
</td></tr>

<tr><td>
<strong><code>float width</code></strong><br>
<strong><code>float height</code></strong>
</td><td>
Width (X axis) and height (Z axis) of the cuboid in meters.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of this item.
</td></tr>

</table>