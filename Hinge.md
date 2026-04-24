A relic from previous SCS games. According to [their wiki](https://modding.scssoft.com/wiki/Documentation/Engine/Game_data#World_definitions), it's "[c]urrently unused. It defined object that could be placed on map and be swung by player truck e.g. swing doors."

As of 1.47, this item has finally been removed from the drop-down menu in the editor. Previously, it was possible to add Hinge items to the map, but attempting to open their property dialog would cause the editor to crash.

[[Item ID|Item type IDs]]: 0x0D (13)  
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

<p>Flags: ?</p>
</td></tr>

<tr><td>
<strong><code>token hinge_model</code></strong>
</td><td>
Unit name of the hinge model, as defined in <code>/def/world/hinge.sii</code>.
</td></tr>

<tr><td>
<strong><code>token model_look_name</code></strong>
</td><td>
Look of the model.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of this item.
</td></tr>

<tr><td>
<strong><code>float min_rot</code></strong>
</td><td>
?
</td></tr>

<tr><td>
<strong><code>float max_rot</code></strong>
</td><td>
?
</td></tr>