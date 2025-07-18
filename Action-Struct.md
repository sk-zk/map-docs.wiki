Represents trigger action parameters in the [[Trigger]] and [[Cutscene]] items.

## Structure

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>token name</code></strong>
</td><td>
Unit name of the trigger action, as defined in <code>/def/world/trigger_action.sii</code>.
</td></tr>

<tr><td>
<strong><code>struct custom_params</code></strong>
</td><td>
Customized actions if supported by the trigger action.
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>u32 num_param_count</code></strong><br>
<strong>(followed by as many floats)</strong><br>
</td><td>
Float parameters.

If <code>num_param_count</code> is 0xFFFFFFFF, there are no custom parameters<br> of any type and none of the following fields are present.
</td></tr>


<tr><td>
<strong><code>u32 str_param_count</code></strong><br>
<strong>(followed by as many strings)</strong><br>
</td><td>
String parameters.
</td></tr>

<tr><td>
<strong><code>u32 target_tag_count</code></strong><br>
<strong>(followed by as many tokens)</strong><br>
</td><td>
?
</td></tr>

<tr><td>
<strong><code>float target_range</code></strong><br>
</td><td>
?
</td></tr>

<tr><td>
<strong><code>u32 action_flags</code></strong><br>
</td><td>

Bits 0-4: Action type.  
&nbsp;&nbsp;&nbsp;&nbsp;0: Default  
&nbsp;&nbsp;&nbsp;&nbsp;1: Condition  
&nbsp;&nbsp;&nbsp;&nbsp;2: Fallback  
&nbsp;&nbsp;&nbsp;&nbsp;3: Mandatory  
&nbsp;&nbsp;&nbsp;&nbsp;4: Condition_Retry  
</td></tr>

</table>
</td></tr>

</table>