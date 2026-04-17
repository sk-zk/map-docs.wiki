Parameters for procedurally placed vegetation. In some items, not all fields are present.

## Structure

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>token vegetation</code></strong>
</td><td>
Unit name of the vegetation type.
</td></tr>

<tr><td>
<strong><code>u16 density</code></strong>
</td><td>
Density of the vegetation. Stored as fixed point number with factor 1/10.
</td></tr>

<tr><td>
<strong><code>u8&nbsp;hi_poly_distance</code></strong>
</td><td>
Cutoff point for high poly models, in meters. Stored as fixed point number with factor 1/10.
</td></tr>

<tr><td>
<strong><code>u8 scale_type</code></strong>
</td><td>
Scale of vegetation models.

&nbsp;&nbsp;&nbsp;&nbsp;0: 80% to 120%  
&nbsp;&nbsp;&nbsp;&nbsp;1: 60% to 100%  
&nbsp;&nbsp;&nbsp;&nbsp;2: 50% to 80%  
&nbsp;&nbsp;&nbsp;&nbsp;3: 100% to 140%  
&nbsp;&nbsp;&nbsp;&nbsp;4: 35% to 50%  
&nbsp;&nbsp;&nbsp;&nbsp;5: 100%  
&nbsp;&nbsp;&nbsp;&nbsp;6: 80%  
&nbsp;&nbsp;&nbsp;&nbsp;7: 60%  
&nbsp;&nbsp;&nbsp;&nbsp;8: 180 to 200%  
</td></tr>

<tr><td>
<strong><code>u16 start</code></strong><br>
<strong><code>u16 end</code></strong>
</td><td>
Where vegetation starts and stops being placed, in meters. Stored as fixed point number with factor 1/10.
</td></tr>

</table>