Parameters for procedurally placed generation. In some items, not all fields are present.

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
Density of the vegetation, multiplied by 10.
</td></tr>

<tr><td>
<strong><code>u8 hi_poly_distance</code></strong>
</td><td>
Cutoff point for high poly models, multiplied by 10.
</td></tr>

<tr><td>
<strong><code>u8 scale_type</code></strong>
</td><td>
<p>Scale of vegetation models.</p>
<p>0 = 80% to 120%<br>
1 = 60% to 100%<br>
2 = 50% to 80%<br>
3 = 100% to 140%<br>
4 = 35% to 50%<br>
5 = 100%<br>
6 = 80%<br>
7 = 60%
</p>
</td></tr>

<tr><td>
<strong><code>u16 start</code></strong><br>
<strong><code>u16 end</code></strong>
</td><td>
Where vegetation starts and stops being placed, multiplied by 10.
</td></tr>

</table>