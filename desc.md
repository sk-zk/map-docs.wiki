The .desc file of a sector. Note that this is the only file which does not contain the usual [[header]].

## Structure

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>u32&nbsp;sector_desc_version</code></strong>
</td><td>
Set to 3 as of 1.61.
</td></tr>

<tr><td>
<strong><code>fixed2 min_boundary</code></strong><br>
<strong><code>fixed2 max_boundary</code></strong><br>
</td><td>
Not sure what these are meant to be. Has something to do with items sticking out the edges of the sector bounds, I think.<br>
Default values are (0, 0) and (4000, 4000).
</td></tr>

<tr><td>
<strong><code>u32 flags</code></strong>
</td><td>
Sectors have flags apparently, but no sector in <code>europe.mbd</code> currently has any.
</td></tr>

<tr><td>
<strong><code>token climate_profile</code></strong>
</td><td>
Climate profile to use for this sector, as defined in <code>/def/climate.sii</code>. The default value is <code>default</code>.
</td></tr>

<tr><td>
<strong><code>token reflection_cube</code></strong>
</td><td>
?
</td></tr>

</table>