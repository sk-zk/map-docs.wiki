[[Item ID|Item type IDs]]: 0x24 (36)  
Item file: base if the sign has a traffic rule associated with it; aux otherwise.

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
Bit 24: Follow road direction  
Bit 26: Water reflection  
Bit 27: Ignore cut planes  
Bit 30: No collision  
</td></tr>

<tr><td>
<strong><code>token sign_model</code></strong>
</td><td>
Unit name of the sign model as defined in <code>/def/world/sign.sii</code>.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of the item.
</td></tr>

<tr><td>
<strong><code>token sign_look</code></strong><br>
<strong><code>token sign_variant</code></strong>
</td><td>
Look and variant of the model.
</td></tr>

<tr><td>
<strong><code>u8 board count</code></strong><br>
<strong><code>array_struct sign_boards</code></strong>
</td><td>
<p>For legacy navigation signs: boards on the sign.</p>
<p>To the best of my knowledge, there are either 0 or 3 entries, even if the sign has 1 or 2 boards.</p>

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>token road</code></strong>
</td><td>
Symbol of the road.
</td></tr>

<tr><td>
<strong><code>token city1</code></strong><br>
<strong><code>token city2</code></strong>
</td><td>
<p>City names.</p>
</td></tr>

</table>

<p>All of the above are overlays defined in <code>/def/world/overlay.sii</code>.</p>

</td></tr>

<tr><td>
<strong><code>string&nbsp;override_template</code></strong>
</td><td>
For template signs, this is the name of the template, as defined in <code>/def/sign/templates.sii</code>. This is not a token, but the full unit name as a string, e.g. <code>"sign_templ.it_51"</code>.
</td></tr>

<tr><td>
<strong><code>struct sign_override</code></strong>
</td><td>
<p>Modified attributes of the template, such as the text content or position of an element. Only exists in the file if the above <code>override_template</code> is not empty.</p>

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>u32 board_override_count</code></strong><br>
<strong><code>array_struct board_overrides</code></strong>
</td><td>
Board overrides. See [[Board override struct]].
</td></tr>

<tr><td>
<strong><code>u32 item_count</code></strong><br>
<strong><code>array_struct items</code></strong>
</td><td>
Field overrides. See [[Sign override struct]].
</td></tr>
</table>
</td></tr>

</table>