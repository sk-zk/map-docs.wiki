[[Item ID|Item type IDs]]: 0x04 (4)  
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
<p>See [[k-DOP item|k‐DOP-item]].</p>

<p>Flags:<br>
Bit 0: Tunnel   <br> 
Bit 1: Custom semaphores    <br>
Bit 2: No collision    <br>
Bit 5: Secret  <br>
Bit 6: Merge roads  <br>
Bit 16: No boundary    <br>
Bit 17: Hide in UI map    <br>
Bit 18: State border (unused)  <br>
Bit 21: No activation  <br>
Bit 22: Left hand traffic  <br>
Bit 23: No detail vegetation  <br>
Bit 24: Water reflection  <br>
Bit 25: Ferry entrance  <br>
Bit 26: Ignore cut planes  <br>
Bit 27: No AI vehicles  <br>
Bit 29: Low poly vegetation  <br>
Bit 30: No terrain shadows
</p>
</td></tr>

<tr><td>
<strong><code>token prefab_model</code></strong>
</td><td>
The unit name of the prefab, as defined in <code>/def/world/prefab.sii</code>.
</td></tr>

<tr><td>
<strong><code>token prefab_variant</code></strong>
</td><td>
The model variant.
</td></tr>

<tr><td>
<strong><code>u32&nbsp;add_parts_count</code></strong><br>
<strong><code>array_token&nbsp;add_parts</code></strong>
</td><td>
A list of enabled additional parts.
</td></tr>

<tr><td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64 node_uids</code></strong>
</td><td>

The UIDs of the nodes of this prefab. 

It's important that the amount, position and rotation of nodes in the map 
matches the nodes of the prefab model. 

The origin node is always node 0 in this list, no matter which one it is,
and you go around clockwise after that (I think).
</td></tr>

<tr><td>
<strong><code>u32 slave_count</code></strong><br>
<strong><code>array_u64 slave_uids</code></strong>
</td><td>
Item UIDs of slave items of this prefab. These items are tied to certain spawnpoint types
of the prefab model, such as trailer unload points and garage buy points.

Slave item types in the game are: [[Bus Stop]], [[Company]], [[Fuel Pump]], [[Garage]], and [[Service]].
Again, it is important that the position of these items in the map matches the prefab model.
</td></tr>

<tr><td>
<strong><code>u64 ferry_link_uid</code></strong>
</td><td>
UID of a [[Ferry]] item if this prefab is the last prefab before a ferry. Set to 0 otherwise.
</td></tr>

<tr><td>
<strong><code>u16 origin_idx</code></strong>
</td><td>
Defines which node is the origin (=red) node.

This number is an index for the ppd file, not the node list above. 
</td></tr>

<tr><td>
<strong><code>array_struct&nbsp;node_infos</code></strong>
</td><td>
<strong>Repeated for each node:</strong><br>
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>token ter_profile</code></strong>
</td><td>
Terrain profile for the terrain assigned to this node.
</td></tr>

<tr><td>
<strong><code>float ter_profile_coef</code></strong>
</td><td>
Terrain coefficient.
</td></tr>
</table>
</td></tr>

<tr><td>
<strong><code>token&nbsp;semaphores</code></strong>
</td><td>
Semaphore profile for this prefab.
</td></tr>

</table>

## Data part
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>token prefab_look</code></strong>
</td><td>
The model look.
</td></tr>

<tr><td>
<strong><code>array_struct node_infos</code></strong>
</td><td>
<p>See [[Prefab node struct]].</p>
<p><strong>Repeated 6 times</strong>, regardless of how many nodes or corners the prefab has.</p>
</td></tr>

<tr><td>
<strong><code>u32&nbsp;vegetation_part_count</code></strong><br>
<strong><code>array_struct vegetation_parts</code></strong>
</td><td>
List of vegetation parts.
</td></tr>

<tr><td>
<strong><code>u32 rnd_seed</code></strong>
</td><td>
The seed used for placing vegetation.
</td></tr>

<tr><td>
<strong><code>u32 veg_sphere_count</code></strong><br>
<strong><code>array_struct&nbsp;veg_spheres</code></strong>
</td><td>
See [[Vegetation sphere struct]].
</td></tr>

<tr><td>
<strong><code>array_struct corners</code></strong>
</td><td>
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>token corner_model</code></strong><br>
<strong><code>token corner_variant</code></strong><br>
<strong><code>token corner_look</code></strong>
</td><td>
The corner model, as defined in <code>/def/world/prefab_corner.sii</code>,<br> and its variant and look.
</td></tr>
</table>
<p><strong>Repeated 6 times</strong>, regardless of how many nodes or corners the prefab has.</p>
</td></tr>

<tr><td>
<strong><code>array_struct quads</code></strong>
</td><td>
<p>Terrain data. See [[Quad info struct]].</p>
<p><strong>Repeated 6 times</strong>, regardless of how many nodes or corners the prefab has.</p>
</td></tr>

</table>