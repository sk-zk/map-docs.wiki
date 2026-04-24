[[Item ID|Item type IDs]]: 0x15 (21)  
Item file: snd

## Structure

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
Bits 0-2: Sound type.  
&nbsp;&nbsp;&nbsp;&nbsp;0: 3D sound  
&nbsp;&nbsp;&nbsp;&nbsp;1: Ambient area  
&nbsp;&nbsp;&nbsp;&nbsp;2: Reverb area
</td></tr>

<tr><td>
<strong><code>token snd_data</code></strong>
</td><td>
Unit name of the sound, as defined in <code>/def/world/sound_item_data.sii</code>.
</td></tr>

<tr><td>
<strong><code>token snd_reverb</code></strong>
</td><td>
Reverb type, as defined in <code>/def/world/sound_item_reverb.sii</code>.
</td></tr>

<tr><td>
<strong><code>float area_width</code></strong><br>
<strong><code>float&nbsp;area_height</code></strong>
</td><td>
Width and height of the area if the item is an ambient area or reverb area. If not, this is ignored.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of the item.
</td></tr>

</table>