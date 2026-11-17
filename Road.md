[[Item ID|Item type IDs]]: 0x03 (3)  
The item has a base part and a data part.

## Base part
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>struct kdop_item</code></strong>
</td><td>

See [[k-DOP item|k‐DOP-item]].

Flags:

Bits 0-1: Left -> terrain noise   
Bits 2-3: Right -> terrain noise    
&nbsp;&nbsp;&nbsp;&nbsp;0: 100%  
&nbsp;&nbsp;&nbsp;&nbsp;1: 50%  
&nbsp;&nbsp;&nbsp;&nbsp;2: 0%  

Bits 4-5: Left -> terrain transition  
Bits 6-7: Right -> terrain transition  
&nbsp;&nbsp;&nbsp;&nbsp;0: 16  
&nbsp;&nbsp;&nbsp;&nbsp;1: 8  
&nbsp;&nbsp;&nbsp;&nbsp;2: 4  
&nbsp;&nbsp;&nbsp;&nbsp;3: 32

Bits 8-9: Left -> sidewalk size  
Bits 10-11: Right -> sidewalk size  
&nbsp;&nbsp;&nbsp;&nbsp;0: 8 m  
&nbsp;&nbsp;&nbsp;&nbsp;1: 4 m  
&nbsp;&nbsp;&nbsp;&nbsp;2: 2 m  
&nbsp;&nbsp;&nbsp;&nbsp;3: 0 m  

Bit 12: Right -> vegetation collision  
Bit 13: Left -> vegetation collision  
Bit 14: Water reflection  
Bit 15: Left hand traffic  
Bit 16: Secret road  
Bit 17: Right -> railings -> Invert railing  
Bit 18: Left -> railings -> Invert railing  
Bit 19: Is city road (legacy system flag)  
Bit 20: Right -> model 0 -> Shift  
Bit 21: Left -> model 0 -> Shift  
Bit 22: No AI vehicles  
Bit 24: High-poly road  
Bit 25: Hide in UI map  
Bit 26: No collision  
Bit 27: No boundary  
Bit 28: Right -> No detail vegetation  
Bit 29: Left -> No detail vegetation  
Bit 30: Stretch terrain (obsolete)  
</td></tr>

<tr><td>
<strong><code>u32 road_flags</code></strong>
</td><td>

Bit 0: Low poly vegetation  
Bit 1: Superfine (legacy system flag)  
Bit 2: Ignore cut planes  
Bit 4: Center blocked  
Bit 5: Right -> model 1 -> Shift  
Bit 6: Right -> model 1 -> Shift  
Bit 7: No terrain shadows  

Byte 1: [[DLC guard]]

Bit 17: Smooth detail vegetation  
Bit 18: Right -> model 0 -> Flip  
Bit 19: Right -> model 1 -> Flip  
Bit 20: Left -> model 0 -> Flip  
Bit 21: Left -> model 1 -> Flip  
Bit 22: Left -> shoulder blocked  
Bit 23: Right -> shoulder blocked  
Bit 24: Left -> railings -> double-sided  
Bit 25: Right -> railings -> double-sided  
Bit 26: Left -> railings -> center part only  
Bit 27: Right -> railings -> center part only  
Bit 28: GPS avoid  
Bit 31: Center -> No detail vegetation
</td></tr>

<tr><td>
<strong><code>token road_look</code></strong>
</td><td>
Unit name of the road, as defined in <code>/def/world/road_look.sii</code> (legacy)
or <code>/def/world/road_look.template.sii</code> (template).
</td></tr>

<tr><td>
<strong><code>token&nbsp;right_lanes_variant</code></strong><br>
<strong><code>token left_lanes_variant</code></strong>
</td><td>
Traffic rules.
</td></tr>

<tr><td>
<strong><code>token right_tmpl_variant</code></strong><br>
<strong><code>token left_tmpl_variant</code></strong>
</td><td>
<p>Road variant on the right and left side.</p>
<p>On single carriageways, only the right variant is used and the left side is ignored.</p>
</td></tr>

<tr><td>
<strong><code>token right_edge_right</code></strong><br>
<strong><code>token right_edge_left</code></strong><br>
<strong><code>token left_edge_right</code></strong><br>
<strong><code>token left_edge_left</code></strong>
</td><td>
Edge models, as defined in <code>/def/world/road_edge.sii</code>.
</td></tr>

<tr><td>
<strong><code>token right_profile</code></strong><br>
<strong><code>float right_profile_coef</code></strong><br>
<strong><code>token left_profile</code></strong><br>
<strong><code>float left_profile_coef</code></strong>
</td><td>
Terrain profile and coefficient on the right and left side.
</td></tr>

<tr><td>
<strong><code>token right_tmpl_look</code></strong><br>
<strong><code>token left_tmpl_look</code></strong>
</td><td>
<p>Road look on the right and left side.</p>
<p>On single carriageways, only the right variant is used and the left side is ignored.</p>
</td></tr>

<tr><td>
<strong><code>token road_material</code></strong>
</td><td>
Road material for legacy roads. Has no effect on template roads.
</td></tr>

<tr><td>
<strong><code>token right_railing</code></strong><br>
<strong><code>s16&nbsp;right_railing_offset</code></strong><br>
<strong><code>token left_railing</code></strong><br>
<strong><code>s16 left_railing_offset</code></strong>
</td><td>
Unit names of the railings, as defined in <code>/def/world/railing.sii</code>, and their offsets in meters, stored as fixed point numbers with factor 1/100.
This is <strong>repeated three times</strong> because there are three models per side.
</td></tr>

<tr><td>
<strong><code>s32 right_road_height</code></strong><br>
<strong><code>s32 left_road_height</code></strong>
</td><td>
<p>Road height offsets. Stored as fixed point number with factor 1/100.</p>
<p>For single carriageways, the left offset only affects the left terrain.</p>
</td></tr>

<tr><td>
<strong><code>u64 node0_uid</code></strong><br>
<strong><code>u64 node1_uid</code></strong>
</td><td>
The UIDs of the backward and forward nodes of the road.
</td></tr>

<tr><td>
<strong><code>float length</code></strong>
</td><td>
<p>Cached length of the road item. See [[Polyline item]].</p>
<p>The minimum length of a road is >0.4 m for Superfine, 1.25 m for High Poly, and 3.75 m for normal resolution.
The maximum length of a road is 1000 m.</p>
</td></tr>

</table>

## Data part

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>token overlay_scheme</code></strong>
</td><td>
Road overlay.
</td></tr>

<tr><td colspan="2">
<strong>The following parameters are repeated for the right and left side:</strong>
</td></tr>

<tr><td>
<strong><code>token right_model</code></strong><br>
<strong><code>s16 right_model_offset</code></strong><br>
<strong><code>s16 right_model_dist</code></strong>
</td><td>
<p>Unit names of the models as defined in <code>/def/world/sign.sii</code>, their offsets, and their distances. The latter two are stored as fixed point number with factor 1/100.
</p>
<p><strong>Appears twice</strong> because there are two models per side.</p>
</td></tr>

<tr><td>
<strong><code>u16 right_terrain_size</code></strong>
</td><td>
Terrain size in meters. Stored as fixed point number with factor 1/10. The maximum size is 6500 m.
</td></tr>

<tr><td>
<strong><code>array_struct right_vegetation</code></strong>
</td><td>
Vegetation settings, see [[Vegetation struct]]. <strong>Repeated three times.</strong>
</td></tr>

<tr><td>
<strong><code>token right_sidewalk</code></strong>
</td><td>
Sidewalk for legacy roads.
</td></tr>

<tr><td>
<strong><code>struct quad_info</code></strong>
</td><td>
Terrain data. See [[Quad Info struct]].
</td></tr>

<tr><td colspan="2">
<strong>End of repeated section</strong>
</td></tr>

<tr><td>
<strong><code>token center_material</code></strong>
</td><td>
Material for the center terrain.
</td></tr>

<tr><td>
<strong><code>u32 center_material_color</code></strong>
</td><td>
Center mat color as RGBA.
</td></tr>

<tr><td>
<strong><code>u16 center_material_rot</code></strong>
</td><td>
UV rotation of the material texture.
</td></tr>

<tr><td>
<strong><code>u32 rnd_seed</code></strong>
</td><td>
The seed used for placing vegetation.
</td></tr>

<tr><td>
<strong><code>float previous_length</code></strong>
</td><td>
Sum of the lengths of all preceding road items.
</td></tr>

<tr><td>
<strong><code>token center_vegetation</code></strong>
</td><td>
Vegetation type for the center.
</td></tr>

<tr><td>
<strong><code>u16 center_veg_density</code></strong>
</td><td>
Vegetation density. Stored as fixed point number with factor 1/10.
</td></tr>

<tr><td>
<strong><code>u8 center_veg_scale</code></strong>
</td><td>
Scale of vegetation models. See [[Vegetation struct]] for possible values.
</td></tr>

<tr><td>
<strong><code>u8 center_veg_offset</code></strong>
</td><td>
Offset from the road in meters. Stored as fixed point number with factor 1/10.
</td></tr>

<tr><td>
<strong><code>u16 left_dvdm</code></strong><br>
<strong><code>u16 right_dvdm</code></strong><br>
<strong><code>u16 left_dvd</code></strong><br>
<strong><code>u16 right_dvd</code></strong>
</td><td>
The start and end of the band, in meters from the road, in which detail vegetation will be rendered. Stored as fixed point number with factor 1/10.
</td></tr>

<tr><td>
<strong><code>u32 veg_sphere_count</code></strong><br>
<strong><code>array_struct veg_spheres</code></strong>
</td><td>
List of vegetation spheres. See [[Vegetation sphere struct]].
</td></tr>


<tr><td>
<strong><code>u32 left_add_part_count</code></strong><br>
<strong><code>array_token left_add_parts</code></strong><br>
<strong><code>u32 right_add_part_count</code></strong><br>
<strong><code>array_token right_add_parts</code></strong>
</td><td>
List of enabled additional parts.
</td></tr>

<tr><td>
<strong><code>u32 left_edge_override_count</code></strong><br>
<strong><code>array_struct left_edge_override</code></strong><br>
<strong><code>u32 right_edge_override_count</code></strong><br>
<strong><code>array_struct right_edge_override</code></strong>
</td><td>
<p>Places edge models along the specified section of the road rather than its entirety. The length of these segments matches the width of three road quads.</p>
<table>
<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>
</td></tr>

<tr><td>
<strong><code>s16 position</code></strong>
</td><td>
Index (in forward direction) of the section where the override begins.
</td></tr>

<tr><td>
<strong><code>u16 count</code></strong>
</td><td>
Length of the override, in sections.
</td></tr>

<tr><td>
<strong><code>token edge</code></strong>
</td><td>
The edge model, as defined in <code>/def/world/road_edge.sii</code>.
</td></tr>

<tr><td>
<strong><code>token look</code></strong>
</td><td>
Look of the edge model.</code>.
</td></tr>

</table>
</td></tr>

<tr><td>
<strong><code>u32 left_variant_override_count</code></strong><br>
<strong><code>array_struct left_variant_override</code></strong><br>
<strong><code>u32 right_variant_override_count</code></strong><br>
<strong><code>array_struct right_variant_override</code></strong>
</td><td>
<p>Applies a model variant to the specified sections of the road rather than its entirety. The length of these segments matches the width of three road quads.</p>
<p>On single carriageways, only the right override applies to the road.</p>
<table>
<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>
</td></tr>

<tr><td>
<strong><code>s16 position</code></strong>
</td><td>
Index (in forward direction) of the section where the override begins.
</td></tr>

<tr><td>
<strong><code>u16 count</code></strong>
</td><td>
Length of the override, in sections.
</td></tr>

<tr><td>
<strong><code>token variant</code></strong>
</td><td>
The variant.
</td></tr>

</table>
</td></tr>

<tr><td>
<strong><code>token right_edge_right_look</code></strong><br>
<strong><code>token right_edge_left_look</code></strong><br>
<strong><code>token left_edge_right_look</code></strong><br>
<strong><code>token left_edge_left_look</code></strong>
</td><td>
Specifies the look of the edge models.
</td></tr>
</table>

## Road resolution
The resolution of a road segment and associated terrain quads can be changed with the _High-poly Road_ and _Superfine_ flags.

For legacy roads, a road without either flag set has a maximum quad size of 15 m. _High-poly_ sets it to 5 m, and the mutually exclusive _Superfine_ sets it to 1 m.

With template roads, only the terrain quads are affected; the road geometry does not change. In addition, _Superfine_ is not available. If set, it has the same effect as _High-poly_.