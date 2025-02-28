## Structure

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>u32 id</code></strong>
</td><td>
The ID of the sign item being changed, as defined by its <code>sign_template_*</code> unit.
</td></tr>

<tr><td>
<strong><code>token area_name</code></strong>
</td><td>
The name of the sign area that is being changed (e.g. <code>ml7</code>), as defined the <code>area_name</code> property in its <code>sign_template_*</code> (without boards) or <code>sign_template_board_binding</code> (with boards).
</td></tr>

<tr><td>
<strong><code>u32&nbsp;attribute_count</code></strong><br>
<strong><code>array_struct&nbsp;attributes</code></strong>
</td><td>
<p>Overridden attributes of this sign item.</p>
<p><strong>For each attribute:</strong></p>

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>u16 type</code></strong>
</td><td>

Data type.  
&nbsp;&nbsp;&nbsp;&nbsp;1: sbyte  
&nbsp;&nbsp;&nbsp;&nbsp;2: int32   
&nbsp;&nbsp;&nbsp;&nbsp;3: uint32  
&nbsp;&nbsp;&nbsp;&nbsp;4: float  
&nbsp;&nbsp;&nbsp;&nbsp;5: string  
&nbsp;&nbsp;&nbsp;&nbsp;6: uint64  
</td></tr>

<tr><td>
<strong><code>u32 index</code></strong>
</td><td>
Index of the overridden attribute in the sign template's <code>sign_template</code> (without boards)<br>or <code>sign_board_template</code> (with boards) definition.
</td></tr>

<tr><td>
<strong><code>[?] [?]value</code></strong>
</td><td>
The new value of the attribute, with the type specified above.
</td></tr>

</table>

Sign text can be formatted with a subset of HTML tags. 

The following tags are currently found in the defs, though other supported tags may exist:

<strong><code>&lt;br&gt;</code></strong> - For line breaks.

<strong><code>&lt;font&gt;</code></strong> - Allows for relative scaling of the text with the `xscale` and `yscale` attributes.

<strong><code>&lt;sub&gt;</code> and <code>&lt;sup&gt;</code></strong> - Subscript and superscript.<br>
This tag has the optional attribute `scale` for setting the relative scale of the text, where 1 means no change, values less than 1 are smaller, and values greater than 1 are bigger than regular text.

</td></tr>

</table>