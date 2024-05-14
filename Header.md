The header of [[.mbd|mbd]], [[.base|base, aux and snd]], [[.aux|base, aux and snd]], [[.snd|base, aux and snd]], [[.data|data]], [[.layer|layer]] and [[.sbd|Selection]] files contains the following:

## Structure

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>u32 core_map_version</code></strong>
</td><td>
The [[map format version]]. The current version as of 1.48.5&ndash;1.50 is 900.
</td></tr>

<tr><td>
<strong><code>token game_id</code></strong>
</td><td>
Always <code>euro2</code>, in both ETS2 and ATS.
</td></tr>

<tr><td>
<strong><code>u32 game_map_version</code></strong>
</td><td>
Always 3. Don't know what this does.
</td></tr>

</table>