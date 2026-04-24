Defines a rectangular cuboid which modifies some rendering settings in the enclosed section of the map.

The size along the X and Z axes is defined by the `width` and `height` properties; the center of this rectangle is set by the X and Z coordinates of the node.

Along the Y axis, the cuboid is infinitely tall from the Y position of the node downwards. In other words, if the node is located at y=100, the camera is affected at y&nbsp;≤&nbsp;100 and unaffected at y&nbsp;>&nbsp;100.

The cuboid may be rotated along the Y axis (yaw), but not the other two.

Renamed from No Weather Area in 1.51.

[[Item ID|Item type IDs]]: 0x0B (11)  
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
Bit 0: No precipitation
</p>
</td></tr>

<tr><td>
<strong><code>float half_size_x</code></strong><br>
<strong><code>float half_size_y</code></strong>
</td><td>
Width (X axis) and height (Z axis) of the cuboid in meters, divided by 2.
</td></tr>

<tr><td>
<strong><code>s32 fog_mask_preset_id</code></strong>
</td><td>

Changes fog behavior within the area.    
&nbsp;&nbsp;&nbsp;&nbsp;0: no change  
&nbsp;&nbsp;&nbsp;&nbsp;1: Indoor  
&nbsp;&nbsp;&nbsp;&nbsp;2: Tunnel  
&nbsp;&nbsp;&nbsp;&nbsp;3: Overpass  
&nbsp;&nbsp;&nbsp;&nbsp;4: Open area
</td></tr>

<tr><td>
<strong><code>token climate</code></strong><br>
</td><td>
Unit name of the climate profile, as defined in <code>/def/climate.sii</code>.
</td></tr>

<tr><td>
<strong><code>token r_cube</code></strong><br>
</td><td>
Unit name of the reflection cube, as defined in <code>/def/relightable_cubemaps.sii</code>(?).
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of this item.
</td></tr>

<table>