[[Item ID|Item type IDs]]: 0x2E (46)  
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

See [[k-DOP item|k‐DOP-item]].  

Flags:  
Bits 0-3: Cutscene type  
&nbsp;&nbsp;&nbsp;&nbsp;0: Viewpoint  
&nbsp;&nbsp;&nbsp;&nbsp;1: Game event  
&nbsp;&nbsp;&nbsp;&nbsp;2: Map scene  
&nbsp;&nbsp;&nbsp;&nbsp;3: Tourist board  
&nbsp;&nbsp;&nbsp;&nbsp;4: Point of interest  
Byte 1: [[DLC guard]]  
Bit 28: Secret viewpoint  
</td></tr>

<tr><td>
<strong><code>u32 tags_count</code></strong><br>
<strong><code>array_token&nbsp;item_tags</code></strong><br>
</td><td>
Tags.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of the item.
</td></tr>

<tr><td>
<strong><code>u32 action_count</code><br>
<code>array_struct actions</code></strong>
</td><td>
Defines the cutscene to play using the same data structure as a [[Trigger]]; see [[Action Struct]].
</td></tr>

</table>