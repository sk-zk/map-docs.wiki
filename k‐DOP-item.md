Each map item begins with a `kdop_item` defining its type, UID, and bounding box, as well as holding various flags.

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>u32&nbsp;item_type</code></strong>
</td><td>
The [[item type ID|Item type IDs]].
</td></tr>

<tr><td>
<strong><code>u64 uid</code></strong>
</td><td>
The UID of the item.
</td></tr>

<tr><td>
<strong><h5><code>struct&nbsp;kdop</code></h5></strong>
</td><td>
See [[k-DOP bounding box|k‐DOP-bounding-box]].
</td></tr>

<tr><td>
<strong><code>u32 flags</code></strong>
</td><td>
Despite the semantics, this is the main flag field for every item type, with each using different, item-specific flags.
</td></tr>

<tr><td>
<strong><code>u8 view_dist</code></strong>
</td><td>
View distance of the item in meters, divided by 10. Default is 400 m. The maximum the game will let you use is 1500 m.
</td></tr>

</table>