## Structure

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>float3&nbsp;center</code></strong>
</td><td>
<p>The position of the sphere.</p>
<p>X is the relative position along the road between 0 and 1 (so 0.75 means 3/4 of the way towards the forward node).</p>
<p>Y describes the Y position of the sphere in meters relative to the terrain height at the sphere's X/Z coordinates (so 1 means 1 meter above ground).</p>
<p>Z describes the position on the axis perpendicular to the road in meters (so 20 means 20 meters into the terrain at X).</p>
</td></tr>

<tr><td>
<strong><code>float&nbsp;radius</code></strong>
</td><td>
The radius of the sphere.
</td></tr>

<tr><td>
<strong><code>u32&nbsp;type</code></strong>
</td><td>

The vegetation modifier to apply inside the sphere.  
&nbsp;&nbsp;&nbsp;&nbsp;1: No vegetation  
&nbsp;&nbsp;&nbsp;&nbsp;2: Low poly vegetation  
&nbsp;&nbsp;&nbsp;&nbsp;3: High poly vegetation  
</td></tr>

</table>
