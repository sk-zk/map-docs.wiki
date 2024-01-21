The k-DOP bounding box of the item, used for rendering and collision detection.

[See here](http://what-when-how.com/advanced-methods-in-computer-graphics/collision-detection-advanced-methods-in-computer-graphics-part-2/) for an explanation. (I don't actually understand this, but I'm sure somebody reading this does.)

Calculating it properly in an external library requires loading the models
referenced in the item, but since you just can recalculate them in the editor, I've decided to ignore them in TruckLib. 

If there are too many items with all values set to 0, the game will crash.

## Structures

<table>
<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>
<tr><td>
<strong><code>array_float minimums</code></strong><br>
<strong><code>array_float maximums</code></strong>
</td><td>
Five values each.
</td></tr>
</table>