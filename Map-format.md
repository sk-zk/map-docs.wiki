This wiki contains some (unofficial) documentation for the binary map format of ETS2 and ATS, using the output of the editor console command `edit_save_text` as a guideline. 

Nothing in this wiki is guaranteed to be 100% accurate; I'm just piecing things together as I go.

Updated for [[map version|Map format version]] 896 (game version 1.46).

## [[.mbd|mbd]]
The root of a map is the [[.mbd|mbd]] file `(mapname).mbd`. It defines various global settings such as the scale of the map.

## Sectors
The content of a map is divided into individual sectors stored in a subfolder with the same name as the map.
Each sector has a size of 4000×4000 units (1 unit = 1 meter) and consists of these files:

* the [[.base, .aux and .snd|base, aux and snd]] files, which contain the items and nodes of the sector.
 The structure of all three files is identical; the only difference is which item types they contain.
* the [[.data|data]] file, which contains the cosmetic stuff for [[Road]] and [[Prefab]]
 items specifically.
* the [[.desc|desc]] file, which describes the sector itself.
* the [[.layer|layer]] file, which stores editor layers.

The .snd and .layer files are optional.

## Data types
Strings in this format are UTF8-encoded Pascal strings with a uint64 length prefix (you know, in case you need a sign with more than four billion characters on it one day).

A [[token]] is an 8-byte type which contains a string of up to 12 characters from a limited character set. It's used as an identifier throughout the Prism engine.

The other data types should be self-explanatory.