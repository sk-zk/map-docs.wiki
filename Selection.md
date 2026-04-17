A selection file (`.sbd`, "selection binary data") holds map items and nodes in almost the same format as a sector file. 

It is used in the game for creating [random events](https://modding.scssoft.com/wiki/Documentation/Engine/Random_Road_Events).

There is no text output for this format that I'm aware of, so I'm just going to make up some identifiers.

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
<strong><code>s32 origin_x</code></strong><br>
<strong><code>s32 origin_y</code></strong><br>
<strong><code>s32 origin_z</code></strong><br>
</td><td>
<p>Origin / center point of the items. Stored as fixed point numbers with factor 1/256.</p>
<p>Basically, if you import a .sbd with the editor, this vector will be subtracted from all node positions.</p>
</td></tr>

<tr><td>
<strong><code>struct kdop</code></strong>
</td><td>
k-DOP bounds of all items (probably). See [[k-DOP bounding box|k‐DOP-bounding-box]].
</td></tr>

<tr><td>
<strong><code>u32 item_count</code></strong><br>
<strong><code>u32 node_count</code></strong>
</td><td>
Amount of items and nodes. In this format, both of these are at the top for some reason, with the lists following after.
</td></tr>

<tr><td>
<strong><code>array_struct&nbsp;items</code></strong>
</td><td>
<p>Contains the items.</p>
<p>Unlike [[sector files|base,-aux-and-snd]], there is no .base/.aux separation, and if an item is split into a .base part and a .data part, both parts are written one after the other.</p>
</td></tr>

<tr><td>
<strong><code>array_struct&nbsp;nodes</code></strong>
</td><td>
Contains the [[nodes|Node]] of the items in this file.
</td></tr>

</table>