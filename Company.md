A [[prefab slave item|Prefab#u32-slave_count]] for company [[prefabs|Prefab]].

Item ID: 0x06 (6)  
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
<p>See [[k-DOP item|k‐DOP-item]].</p>
<p>Flags:<br>
Bit 31: Always 1.</p>
</td></tr>

<tr><td>
<strong><code>token&nbsp;linked_city_name</code></strong>
</td><td>
<p>The city this company is located in, as defined in <code>/def/city.sii</code>.</p>
<p>If the company is not inside a [[City]] item, the game will display the error message "Company at position x;y;z is not inside city area".</p>
</td></tr>

<tr><td>
<strong><code>u64 linked_item_uid</code></strong>
</td><td>
The UID of the prefab this item is linked to.
</td></tr>

<tr><td>
<strong><code>token company_name</code></strong>
</td><td>
Unit name of the company, as defined in <code>/def/company/&lt;company&gt;.sui</code>.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
<p>The UID of the main node of this item.</p>
<p>This node is linked to the <code>CompanyPoint</code> spawn point type of the prefab model.</p>
</td></tr>

<tr><td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64&nbsp;node_uids</code></strong>
</td><td>
UIDs of nodes which represent the prefab's spawn points.
</td></tr>

<tr><td>
<strong><code>array_u32&nbsp;node_flags</code></strong><br>
</td><td>
<p>A flag field for each spawn point.</p>
<p>
Bits 0-3: The spawn point type.<br>
&nbsp;&nbsp;&nbsp;&nbsp;1: Parking spot (easy)<br>
&nbsp;&nbsp;&nbsp;&nbsp;2: Parking spot (medium)<br>
&nbsp;&nbsp;&nbsp;&nbsp;3: Parking spot (difficult)<br>
&nbsp;&nbsp;&nbsp;&nbsp;4: Trailer spawn point<br>
&nbsp;&nbsp;&nbsp;&nbsp;5: Load point(?)<br>
Bits 4-7: Trailer length from 14 m (0000) to 28 m (1110). 1111 means unlimited.<br>
Bits 16-19: Trailer type.<br>
&nbsp;&nbsp;&nbsp;&nbsp;0: Any trailer<br>
&nbsp;&nbsp;&nbsp;&nbsp;1: Box trailer<br>
&nbsp;&nbsp;&nbsp;&nbsp;2: Tank trailer<br>
&nbsp;&nbsp;&nbsp;&nbsp;3: Dump & Bulk<br>
&nbsp;&nbsp;&nbsp;&nbsp;4: Platform, Log & Container<br>
&nbsp;&nbsp;&nbsp;&nbsp;5: Livestock<br>
&nbsp;&nbsp;&nbsp;&nbsp;6: Log trailer<br>
</p>
</td></tr>

</table>
