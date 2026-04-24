Defines a rectangular area in which, if the camera is inside it, the view distance property of child items is ignored and items are rendered even if their distances exceed the usual limit of 1500 m.

Child items can be either dedicated models defined in <code>/def/world/far_model.sii</code> or regular map items. In the latter case, item types that can be parented by a Far Model are [[Bezier Patch]], [[Buildings]], [[Curve]], [[Model]], and [[Terrain]].

[[Item ID|Item type IDs]]: 0x2B (43)  
Item file: aux

## Structure
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr>
<td>
<strong><code>struct kdop_item</code></strong>
</td>
<td>
<p>See [[k-DOP item|k‐DOP-item]].</p>
<p>Flags:<br>
Bit 0: Water reflection<br>
Bit 1: Use map items<br>
Bit 2: Far shadows
</td>
</tr>

<tr>
<td>
<strong><code>float half_size_x</code><br>
<code>float half_size_y</code></strong>
</td>
<td>
<p>Width (X axis) and height (Z axis) of the area, in meters, in which the models will be visible, divided by 2.</p>
</td>
</tr>

<tr>
<td>
<strong><code>u32 model_count</code></strong>
</td>
<td>
<p>Amount of models. It appears that, as of 1.46 (map version 896), there is no longer a limit on how many models you can add to one Far Model item.</p>
<p>If "Use map items" is true, this field is 0.</p>
</td>
</tr>

<tr><td colspan="2">
<strong>Repeated for each:</strong>
</td></tr>

<tr>
<td>
<strong><code>token model</code></strong>
</td>
<td>
Unit name of the model, as defined in <code>/def/world/far_model.sii</code>.
</td>
</tr>

<tr>
<td>
<strong><code>float3 scale</code></strong>
</td>
<td>
Relative scale of the model.
</td>
</tr>

<tr><td colspan="2">
<strong>End of repeated section</strong>
</td></tr>

<tr>
<td>
<strong><code>u32&nbsp;children_count</code></strong><br>
<strong><code>u64&nbsp;child_uid</code>&nbsp;<b>(repeated)</b>&nbsp;</strong>
</td>
<td>
<p>UIDs of referenced map items parented by this Far Model.</p>
<p>If "Use map items" is true, <code>children_count</code> is 0.</p>
</td>
</tr>

<tr>
<td>
<strong><code>u32 node_count</code><br>
<code>array_u64 node_uids</code></strong>
</td>
<td>
UIDs of the nodes of the item. The first entry is the node of this Far Model item itself, the others are the model nodes (if "Use map items" is false).
</td>
</tr>

</table>