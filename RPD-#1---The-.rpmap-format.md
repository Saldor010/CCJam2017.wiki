## Ramuthra's Plane Documentation Article #1
### The .rpmap format

The .rpmap format is the format Ramuthra's Plane uses to load and save map files. It is built mostly off of hexadecimal entries, separated by new line characters.

The first three lines of an .rpmap file are interpreted like so:
1. The name of the map
2. The width (xSize is the system variable equivalent) of the map
3. The height (ySize is the system variable equivalent) of the map

After the first three lines, the program shifts through the file line by line to add entries to either the tileMap or the entityMap until the program runs out of lines to read. These entries are interpreted like so:

`07A1011050`

* The first two hexadecimal digits (07) are the X position of the entry,
* The next two digits (A1) are the Y position of the entry,
* The next three digits (011) are the type of the entry,
* The next two digits (05) are the metadata of the entry,
* and the last digit (0) determines whether the entry is a tile or an entity (0 for tile, 1 for entity).
