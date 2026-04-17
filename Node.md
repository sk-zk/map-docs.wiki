A node is a point with a position and rotation. Map items reference nodes to define their position and orientation in the map.

## Structure
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>u64 uid</code></strong>
</td><td>
The UID of the node.
</td></tr>

<tr><td>
<strong><code>fixed3 position</code></strong>
</td><td>
The position of the node (global, not relative to the sector). Stored as fixed point numbers with factor 1/256.
</td></tr>

<tr><td>
<strong><code>quaternion rotation</code></strong>
</td><td>
The rotation of the node.
</td></tr>

<tr><td>
<strong><code>u64&nbsp;backward_item_uid</code></strong><br>
<strong><code>u64 forward_item_uid</code></strong>
</td><td>
<p>UIDs of the backward and forward items.</p>
<p>For polyline items such as [[roads|Road]], the backward item is the item "behind" the node and
the forward item is the item "in front of" the node relative to the direction of the referenced items.</p>
<p>For [[prefabs|Prefab]], nodes with nothing attached to them hold the prefab as forward item. When a polyline item is attached to a prefab node, whether the prefab is the backward or forward item depends on the direction of the attached item. When another prefab is attached to a prefab node, 
the order is irrelevant unless one of the nodes is the origin, which must hold its prefab as the forward item.</p>
<p>For single node items or path items, the forward item is the item and the backward item is null.</p>
</td></tr>

<tr><td>
<strong><code>u32 flags</code></strong>
</td><td>
Flags:  

Bit 0: Is red node  
Bit 1: Is country border  
Bit 2: Free rotation  
Bit 3: Is curve locator  
Bit 4: Player vehicle type change  
Bit 5: Forward item: Truck  
Bit 6: Forward item: Bus  
Bit 7: Forward item: Car  
Byte 1: Forward country ID  
Byte 2: Backward country ID  
Bit 26: Locked  
Bit 28: Backward item: Truck  
Bit 29: Backward item: Bus  
Bit 30: Backward item: Car

Country IDs can be found in <code>/def/country</code>.
</td></tr>

</table>