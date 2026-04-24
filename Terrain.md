Standalone terrain.

[[Item ID|Item type IDs]]: 0x01 (1)  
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

Flags:  
Bits 0-1: Right -> terrain noise  
&nbsp;&nbsp;&nbsp;&nbsp;0: 100%  
&nbsp;&nbsp;&nbsp;&nbsp;1: 50%  
&nbsp;&nbsp;&nbsp;&nbsp;2: 0%  

Bits 2-3: Right -> terrain transition  
&nbsp;&nbsp;&nbsp;&nbsp;0: 16  
&nbsp;&nbsp;&nbsp;&nbsp;1: 8  
&nbsp;&nbsp;&nbsp;&nbsp;2: 4  
&nbsp;&nbsp;&nbsp;&nbsp;3: 32

Bits 4-5: Step size  
&nbsp;&nbsp;&nbsp;&nbsp;0: 4 m  
&nbsp;&nbsp;&nbsp;&nbsp;1: 16 m  
&nbsp;&nbsp;&nbsp;&nbsp;2: 12 m  
&nbsp;&nbsp;&nbsp;&nbsp;3: 2 m   

Bit 6: Right -> Vegetation collision  
Bit 7: Water reflection  
Bit 8: Invert railing  
Bit 9: No collision  
Bit 10: No boundary  
Bit 11: Right -> No detail vegetation  
Bit 12: Stretch terrain (obsolete)  
Bit 13: Low poly vegetation  
Bit 14: Ignore cut planes  
Bit 16: No terrain shadows  
Bit 18: Smooth detail vegetation  
Bit 19: Adaptive tessellation  
Bits 24-25: Left -> terrain noise  
Bits 26-27: Left -> terrain transition  
Bit 28: Left -> vegetation collision  
Bit 29: Left -> no detail vegetation  
</td></tr>

<tr><td>
<strong><code>u64 node0_uid</code></strong><br>
<strong><code>u64 node1_uid</code></strong>
</td><td>
UID of the backward and forward node of the item.
</td></tr>

<tr><td>
<strong><code>float3 node0_offset</code></strong><br>
<strong><code>float3 node1_offset</code></strong>
</td><td>
When the terrain geometry is generated, these offsets are added to the positions of the backward
and forward nodes respectively.
</td></tr>

<tr><td>
<strong><code>float length</code></strong>
</td><td>
Cached length of the terrain segment; see [[Polyline item]]. <code>node0_offset</code> and <code>node1_offset</code> are ignored.

The minimum length of a terrain is step size / 2; the maximum length of a terrain is 99999 m.
</td></tr>

<tr><td>
<strong><code>float previous_length</code></strong>
</td><td>
Sum of the lengths of all preceding terrain items.
</td></tr>

<tr><td>
<strong><code>u32 rnd_seed</code></strong>
</td><td>
The seed used for placing vegetation.
</td></tr>

<tr><td>
<strong><code>token railing</code></strong><br>
<strong><code>s16 railing_offset</code></strong>
</td><td>
Railing model and its offset in meters, stored as fixed point number with factor 1/100. This is <strong>repeated three times</strong> because there are three models.
</td></tr>

<tr><td colspan="2">
<strong>The following parameters are repeated for the right and left side:</strong>
</td></tr>

<tr><td>
<strong><code>u16 right_terrain_size</code></strong>
</td><td>
Terrain size in meters. Stored as fixed point number with factor 1/10. The maximum size is 6500 m.
</td></tr>

<tr><td>
<strong><code>token right_profile</code></strong><br>
<strong><code>float right_profile_coef</code></strong>
</td><td>
Terrain profile and coefficient.
</td></tr>

<tr><td>
<strong><code>token right_prev_profile</code></strong><br>
<strong><code>float&nbsp;right_prev_profile_coef</code></strong>
</td><td>
Profile and coefficient for the <em>previous</em> terrain in the chain.

Not sure why this is cached here, but terrains won't generate properly
if it's just left blank.
</td></tr>

<tr><td>
<strong><code>array_struct vegetation</code></strong>
</td><td>
Three vegetation structs, see [[Vegetation struct]].
</td></tr>

<tr><td>
<strong><code>u16 right_dvdm</code></strong><br>
<strong><code>u16 right_dvd</code></strong>
</td><td>
No Detail Vegetation From and To settings. Stored as fixed point number with factor 1/10.
</td></tr>

<tr><td colspan="2">
<strong>End of repeated section</strong>
</td></tr>

<tr><td>
<strong><code>u32 veg_sphere_count</code></strong><br>
<strong><code>array_struct veg_spheres</code></strong>
</td><td>
List of vegetation spheres. See [[Vegetation sphere struct]].
</td></tr>

<tr><td>
<strong><code>struct quad_info</code></strong>
</td><td>
Terrain data. See [[Quad info struct]]. Repeated for right and left side.
</td></tr>

<tr><td>
<strong><code>token right_edge</code></strong><br>
<strong><code>token right_edge_look</code></strong><br>
<strong><code>token left_edge</code></strong><br>
<strong><code>token left_edge_look</code></strong>
</td><td>
Edge models.
</td></tr>

</table>