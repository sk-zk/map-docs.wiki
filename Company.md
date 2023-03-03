A [[prefab slave item|Prefab#u32-slave_count]] for company [[prefab]]s.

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
<p>See [[kDOP item]].</p>
<p>Flags:</p>
<p>Bit 31: Always 1.</p>
</td></tr>

<tr><td>
<strong><code>token company_name</code></strong>
</td><td>
Name of the company.
</td></tr>

<tr><td>
<strong><code>token city_name</code></strong>
</td><td>
<p>The city this company is in, as defined in <code>/def/city.sii</code>.</p>
<p>If the company is not inside a [[City]] item, the game will display the error message "Company at position x;y;z is not inside city area".</p>
</td></tr>

<tr><td>
<strong><code>u64 prefab_uid</code></strong>
</td><td>
The UID of the prefab this item is linked to.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
<p>The UID of the main node of this item.</p>
<p>This node is linked to the CompanyPoint spawn point type of the prefab model.</p>
</td></tr>

<tr><td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64&nbsp;node_uids</code></strong>
</td><td>
Repeated six times, with UIDs of nodes which represent the following spawn point types:

* UnloadEasy
* UnloadMedium
* UnloadHard
* Trailer
* (unknown)
* LongTrailer
</td></tr>

</table>
