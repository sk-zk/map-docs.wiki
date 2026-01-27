## Structure

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>token area_name</code></strong>
</td><td>
The name of the sign area that is being changed (e.g. <code>ml7</code>), which is the name of the corresponding locator in the model file.
</td></tr>

<tr><td>
<strong><code>u8 flags</code></strong>
</td><td>
Bit 0: <code>x</code> and <code>y</code> fields are present<br>
Bit 1: <code>board_def</code> field is present
</td></tr>

<tr><td>
<strong><code>s8 x</code></strong><br>
<strong><code>s8 y</code></strong>
</td><td>
X and Y offset of the board between -1.0 and 1.0. Stored as fixed point number with factor 1/127. Only present if bit 0 is set in <code>flags</code>.
</td></tr>

<tr><td>
<strong><code>token&nbsp;board_def</code></strong>
</td><td>
The board to use, as defined in <code>/def/sign/boards.sii</code>. Only present if bit 1 is set in <code>flags</code>.
</td></tr>

</table>