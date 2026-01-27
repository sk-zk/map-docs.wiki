## Structure

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>token area_name</code></strong>
</td><td>
The name of the sign area that is being changed (e.g. <code>ml7</code>), as defined the <code>area_name</code> property in its <code>sign_template_*</code> (without boards) or <code>sign_template_board_binding</code> (with boards).
</td></tr>

<tr><td>
<strong><code>u8 flags</code></strong>
</td><td>
Unknown.
</td></tr>

<tr><td>
<strong><code>s8 x</code></strong><br>
<strong><code>s8 y</code></strong>
</td><td>
X and Y offset of the board between -1.0 and 1.0. Stored as fixed point number with factor 1/127.
</td></tr>

<tr><td>
<strong><code>token&nbsp;board_def</code></strong>
</td><td>
The board to use, as defined in <code>/def/sign/boards.sii</code>.
</td></tr>

</table>